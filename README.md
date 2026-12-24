# Guess Game no Kubernetes (k3d)

Este é o meu trabalho da Unidade 2. Peguei o jogo de adivinhação ([fams/guess_game](https://github.com/fams/guess_game)), que na Unidade 1 rodei com Docker Compose, e passei para o Kubernetes usando o k3d, com HPA no backend.

## Arquitetura

![Arquitetura do Guess Game no k3d](docs/arquitetura.png)

## Componentes instalados

Estes são os objetos que a aplicação cria no cluster:

| Componente | Objeto | Arquivo em `k8s/` | Função |
|---|---|---|---|
| `guess-game` | Namespace | `00-namespace.yaml` | Isola os recursos da aplicação |
| `frontend` | Deployment (1 pod) e Service NodePort | `frontend.yaml` | NGINX que serve o React e faz o proxy reverso |
| `nginx-conf` | ConfigMap | `nginx-configmap.yaml` | Configuração do NGINX |
| `backend` | Deployment (2 pods) e Service ClusterIP | `backend.yaml` | API em Python/Flask; o Service balanceia as conexões entre os pods |
| `backend-hpa` | HorizontalPodAutoscaler | `hpa.yaml` | Escala o backend de 2 a 4 pods, com alvo de 50% de CPU |
| `postgres` | StatefulSet e Service `db` | `postgres.yaml` | Banco de dados |
| `pgdata-postgres-0` | PersistentVolumeClaim (1 Gi) | `postgres.yaml` | Mantém os dados quando o pod do banco é recriado |
| `postgres-secret` | Secret | `secret.yaml` | Nome do banco, usuário e senha |
| metrics-server | já vem no k3d | — | Fornece a métrica de CPU usada pelo HPA |

Publiquei as imagens no meu Docker Hub, então não precisa fazer build:

- `regianelopes/guess-backend:1.0`
- `regianelopes/guess-frontend:1.0`
- `postgres:16` (oficial)

## Pré-requisitos

- Docker, [k3d](https://k3d.io), `kubectl` e Git. Na máquina virtual do curso, o Docker, o k3d e o `kubectl` precisam ser instalados antes, com os instaladores que já vêm nela
- Helm 3, somente para a opção B
- Porta 8080 livre e acesso à internet para baixar as imagens

## Instalação

Clone o repositório e entre na pasta:

```bash
git clone https://github.com/regianenogueira/trabalho-k8s-guess-game.git
cd trabalho-k8s-guess-game
```

Depois crie o cluster. O `-p` liga a porta 8080 da máquina à porta 30080 do nó:

```bash
k3d cluster create guess -p "8080:30080@server:0" --wait
```

Agora é só escolher **uma** das duas opções abaixo.

Na primeira vez as imagens são baixadas da internet, e em máquina virtual isso pode passar de 10 minutos. Se o comando de espera der timeout, dá para acompanhar com `kubectl -n guess-game get pods`.

### Opção A: manifestos (kubectl)

```bash
kubectl apply -f k8s/
kubectl -n guess-game rollout status deploy/backend --timeout=900s
kubectl -n guess-game rollout status deploy/frontend --timeout=900s
```

### Opção B: Helm Chart

```bash
helm install guess-game k8s/helm/guess-game -n guess-game --create-namespace --wait --timeout 15m
```

Não dá para usar as duas no mesmo cluster, porque os recursos têm os mesmos nomes. Para trocar, apague antes com `kubectl delete namespace guess-game`.

Se quiser mudar algum valor, use `--set`, por exemplo `--set postgres.password=outra-senha` ou `--set backend.hpa.maxReplicas=6`. Todos estão em `k8s/helm/guess-game/values.yaml`.

## Acesso

Abra **http://localhost:8080**.

1. Em **Maker**, digite uma senha e crie o jogo. Copie o ID exibido.
2. Em **Breaker**, informe o ID e tente adivinhar a senha.

### Cluster já existente (sem o mapeamento de porta)

Se o cluster já existia, use o port-forward e deixe o comando aberto:

```bash
kubectl -n guess-game port-forward svc/frontend 8080:80
```

## Verificação

```bash
kubectl -n guess-game get pods,svc,pvc,hpa
curl http://localhost:8080/health        # {"status":"ok"}
```

Devem aparecer um pod de frontend, dois de backend e um de Postgres, todos `Running` e `1/1`. O HPA mostra `<unknown>` no primeiro minuto, até chegarem as métricas.

## Testando o autoscale (HPA)

Para ver o HPA funcionando, eu gero carga de dentro do próprio cluster:

```bash
kubectl -n guess-game run load --image=busybox:1.36 --restart=Never -- /bin/sh -c 'for i in 1 2; do while true; do wget -q -O /dev/null http://backend:5000/health; done & done; wait'
```

Em outro terminal, acompanhe (Ctrl+C para sair):

```bash
kubectl -n guess-game get hpa backend-hpa --watch
```

Em um ou dois minutos o backend passa de 2 para até 4 pods. Para encerrar a carga:

```bash
kubectl -n guess-game delete pod load
```

A volta para 2 pods demora uns 5 minutos, que é o tempo padrão de estabilização do HPA.

## Resiliência

- **Queda de um pod:** o Deployment (ou StatefulSet) cria outro. Teste com `kubectl -n guess-game delete pod postgres-0`.
- **Persistência:** os jogos continuam existindo depois que o pod do banco é recriado, porque os dados estão no PVC.
- **Subida ordenada:** o `initContainer` do backend espera o banco responder antes de iniciar a aplicação.
- **Reconexão:** nos testes, vi que a aplicação abre uma única conexão com o banco quando inicia e não reconecta. Como eu não quis mexer no código, a liveness probe do backend faz uma consulta de verdade a cada 30 s (no registro `healthcheck`, criado pelo `initContainer`). Se o Postgres reiniciar, o Kubernetes reinicia os backends e o jogo volta em cerca de 2 minutos. Nesse intervalo podem aparecer erros 500 ou 502.
- **Máquinas lentas:** a `startupProbe` dá até 5 minutos para o backend iniciar antes das outras verificações.

## Atualização dos componentes

Para atualizar, é só trocar a versão da imagem. Com manifestos, edite a linha `image:` e rode `kubectl apply -f k8s/`. Com Helm:

```bash
helm upgrade guess-game k8s/helm/guess-game -n guess-game --set backend.tag=1.1
```

O Deployment faz rolling update, sem derrubar todos os pods de uma vez. Para voltar, use `helm rollback guess-game -n guess-game` ou `kubectl -n guess-game rollout undo deploy/backend`. No Postgres, trocar de versão principal (por exemplo, 16 para 17) exige migrar os dados.

## Decisões de projeto

- Usei **NodePort** para expor só o frontend. O backend e o banco ficam internos (ClusterIP). Não usei ingress controller porque o enunciado não exige.
- O React usa caminhos relativos (`/create`, `/guess`), e o NGINX encaminha para o backend. Assim a mesma imagem funciona por NodePort ou port-forward, em qualquer porta.
- Não alterei o código da aplicação.
- A senha no `secret.yaml` é só um exemplo de laboratório. Em um ambiente real eu não colocaria no Git.

## Problemas comuns

| Sintoma | O que verificar |
|---|---|
| Falha ao criar o cluster por porta em uso | Libere a porta 8080 ou use `-p "8081:30080@server:0"` e acesse a 8081 |
| `ImagePullBackOff` | Acesso da máquina ao Docker Hub |
| Backend parado em `Init:0/1` | `kubectl -n guess-game logs deploy/backend -c init-db` e o estado do pod `postgres-0` |
| Página não abre em localhost:8080 | O cluster foi criado sem o `-p`; use o port-forward |
| Erro 500 ao tentar adivinhar | ID de jogo que não existe (limitação da aplicação original) |
| VM do curso sem internet no VirtualBox | A placa pode ter outro nome. Veja com `ip -br a` e ative com `sudo ip link set enp0s17 up` e `sudo dhcpcd enp0s17` |

## Remoção

```bash
k3d cluster delete guess
```

## Reconstruindo as imagens (opcional)

Só é necessário se o código mudar:

```bash
docker build -t regianelopes/guess-backend:1.1 backend
docker build -t regianelopes/guess-frontend:1.1 frontend
```
