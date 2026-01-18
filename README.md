# app3

Aplicação Kubernetes gerada automaticamente via Backstage Scaffolder.

## Informações da Aplicação

- **Nome**: app3
- **Time**: app3
- **Ambiente**: dev
- **Porta**: 3000
- **Healthcheck**: /health

## Estrutura do Projeto

```
.
├── app.js              # Aplicação Node.js principal
├── package.json        # Dependências e scripts
├── Dockerfile          # Imagem Docker da aplicação
├── .dockerignore       # Arquivos ignorados no build
├── catalog-info.yaml   # Metadados para o Backstage
└── helm/              # Helm Chart
    └── app/
        ├── Chart.yaml
        ├── values.yaml
        └── templates/
            ├── deployment.yaml
            ├── service.yaml
            ├── ingress.yaml
            └── ...
```

## Como Executar Localmente

```bash
# Instalar dependências (se houver)
npm install

# Executar aplicação
npm start

# Ou diretamente
node app.js
```

A aplicação estará disponível em `http://localhost:3000`

## Endpoints

- `GET /` - Mensagem de boas-vindas
- `GET /health` - Healthcheck
- `GET /info` - Informações da aplicação

## Build da Imagem Docker

```bash
# Build da imagem
docker build -t app3:latest .

# Executar container
docker run -p 3000:3000 app3:latest
```

## Deploy com Helm

```bash
# Instalar o chart
helm install app3 ./helm/app

# Atualizar o chart
helm upgrade app3 ./helm/app

# Verificar status
helm status app3

# Desinstalar
helm uninstall app3
```

## GitOps com ArgoCD

Esta aplicação está configurada para ser gerenciada via **GitOps** usando **ArgoCD**.

### O que é GitOps?

GitOps é uma metodologia onde o repositório Git é a **fonte da verdade** para o estado desejado da infraestrutura e aplicações. Qualquer mudança deve ser feita via Git, e o ArgoCD sincroniza automaticamente o cluster Kubernetes com o estado definido no Git.

### Como Funciona?

1. **ArgoCD Application**: Um Application foi criado automaticamente no ArgoCD apontando para este repositório
2. **Monitoramento**: O ArgoCD monitora este repositório e detecta mudanças
3. **Sincronização**: Quando há mudanças (commits), o ArgoCD sincroniza automaticamente o cluster
4. **Rollback**: Se algo der errado, você pode reverter um commit ou fazer rollback via ArgoCD

### Application ArgoCD Criado

- **Nome**: `app3-dev`
- **Repositório**: Este repositório
- **Caminho**: `helm/app`
- **Namespace**: `app3-dev`
- **Sincronização**: Automática com auto-healing

### Ver Status no ArgoCD

1. Acesse o ArgoCD UI (geralmente em `http://localhost:8081` ou URL configurada)
2. Procure pelo Application: `app3-dev`
3. Veja o status de sincronização, health e recursos implantados

### Workflow GitOps

1. **Fazer mudanças**: Edite os manifests em `helm/app/` ou `helm/app/values.yaml`
2. **Commit e Push**: Faça commit e push das mudanças
   ```bash
   git add helm/app/values.yaml
   git commit -m "feat: atualizar configurações"
   git push origin main
   ```
3. **ArgoCD detecta**: O ArgoCD detecta automaticamente as mudanças
4. **Sync automático**: O ArgoCD sincroniza o cluster (se auto-sync estiver habilitado)
5. **Aplicação atualizada**: Sua aplicação é atualizada no cluster

### Para Múltiplos Ambientes

Você pode ter múltiplos Applications no ArgoCD para diferentes ambientes:

- `app3-dev` - aponta para branch `dev`
- `app3-staging` - aponta para branch `staging`
- `app3-prod` - aponta para branch `prod` ou tag

Cada ambiente pode ter:
- Namespace diferente
- Valores diferentes do Helm (`values-dev.yaml`, `values-staging.yaml`, etc.)
- Políticas de sincronização diferentes (dev: auto-sync, prod: manual sync)

### Referência

Veja `argocd/application.yaml.example` para exemplo de manifest do ArgoCD Application.

## Personalização

### Variáveis de Ambiente

A aplicação aceita as seguintes variáveis de ambiente:

- `PORT` - Porta da aplicação (padrão: 3000)
- `APP_NAME` - Nome da aplicação (padrão: app3)
- `HEALTHCHECK_PATH` - Caminho do healthcheck (padrão: /health)
- `ENVIRONMENT` - Ambiente de execução (padrão: dev)

### Helm Values

Edite `helm/app/values.yaml` para personalizar:

- Recursos (CPU/Memória)
- Número de réplicas
- Configurações de ingress
- Variáveis de ambiente
- Healthchecks

## Boas Práticas Implementadas

✅ **Segurança**
- Container roda como usuário não-root
- Security contexts configurados
- Service account dedicada

✅ **Observabilidade**
- Healthchecks configurados (liveness e readiness)
- Endpoints de monitoramento
- Labels padronizados

✅ **Confiabilidade**
- Graceful shutdown
- Pod Disruption Budget (opcional)
- Rolling updates configurados

✅ **Manutenibilidade**
- Código documentado
- Helm Chart bem estruturado
- Valores configuráveis

## Próximos Passos

1. **CI/CD**: Configure pipelines para build e deploy automático
2. **Monitoramento**: Adicione métricas (Prometheus) e logs (ELK/Loki)
3. **Secrets**: Configure secrets do Kubernetes para dados sensíveis
4. **ConfigMaps**: Use ConfigMaps para configurações específicas do ambiente
5. **Autoscaling**: Configure HPA (Horizontal Pod Autoscaler) se necessário

## Suporte

Para suporte, entre em contato com o time: **app3**

