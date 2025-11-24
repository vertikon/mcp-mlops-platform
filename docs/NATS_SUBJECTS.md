# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-mlops-platform.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-mlops-platform.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-mlops-platform.state.mcp.create` - Criação de novo MCP
- `mcp-mlops-platform.state.mcp.update` - Atualização de MCP existente
- `mcp-mlops-platform.state.mcp.delete` - Exclusão de MCP
- `mcp-mlops-platform.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-mlops-platform.state.events.>` - Todos os eventos de estado
- `mcp-mlops-platform.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-mlops-platform.state.events.template` - Eventos relacionados a templates
- `mcp-mlops-platform.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-mlops-platform.state.cache.invalidate` - Invalidação de cache
- `mcp-mlops-platform.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-mlops-platform.mcp.generate` - Geração de projeto MCP
- `mcp-mlops-platform.mcp.validate` - Validação de projeto MCP
- `mcp-mlops-platform.mcp.deploy` - Deploy de projeto MCP
- `mcp-mlops-platform.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-mlops-platform.mcp.handlers.>` - Todos os handlers MCP
- `mcp-mlops-platform.mcp.handlers.tools` - Handlers de tools
- `mcp-mlops-platform.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-mlops-platform.ai.chat` - Requisições de chat
- `mcp-mlops-platform.ai.rag` - Operações de RAG
- `mcp-mlops-platform.ai.memory` - Operações de memória
- `mcp-mlops-platform.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-mlops-platform.ai.models.>` - Operações com modelos
- `mcp-mlops-platform.ai.models.load` - Carregamento de modelo
- `mcp-mlops-platform.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-mlops-platform.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-mlops-platform.infrastructure.storage.>` - Operações de storage
- `mcp-mlops-platform.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-mlops-platform.services.orchestration.>` - Operações de orquestração
- `mcp-mlops-platform.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-mlops-platform.monitoring.metrics.>` - Publicação de métricas
- `mcp-mlops-platform.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-mlops-platform.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-mlops-platform.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-mlops-platform.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-mlops-platform.<componente>.<evento>` ou `mcp-mlops-platform.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-mlops-platform-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-mlops-platform.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-mlops-platform.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-mlops-platform.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-mlops-platform.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

