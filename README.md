# Workshop Product Engineering · TDC POA 2026

Materiais do workshop **"Product Engineering: da ideia ao primeiro produto funcional"**.

| | |
|---|---|
| **Slides** | [Abrir a apresentação](https://josias-oliveira.github.io/tdc-poa-2026-product-engineering/) |
| **Skill** | [`product-engineering-workshop.zip`](product-engineering-workshop.zip) · como instalar em [Antes do workshop](#antes-do-workshop-15-min-em-casa) |
| **Contato** | [josias.work](https://josias.work) |

No fim do workshop, cada pessoa sai com:

1. Uma **spec de uma página**
2. Um **produto funcionando, publicado com link**
3. Uma **revisão** com os ajustes aplicados
4. Um **plano de medição**

Tudo é feito no **Claude**, com a sua própria conta. Ninguém precisa programar nem instalar ferramentas de desenvolvimento. Dá para fazer o workshop inteiro sozinho.

## Como usar este repositório

| Quando | O que fazer | Onde |
|---|---|---|
| **Antes** do workshop, em casa | Preparar a conta e instalar a skill (15 min) | [Antes do workshop](#antes-do-workshop-15-min-em-casa) |
| **No dia** | Seguir as etapas digitando os comandos no Claude | [No dia: o passo a passo](#no-dia-o-passo-a-passo) |
| **Travou** em qualquer momento | Digitar `travei` no Claude | [Problemas comuns](#problemas-comuns) |
| **Depois** | Olhar os dados em 7 dias | [Depois do workshop](#depois-do-workshop) |

---

## Antes do workshop (15 min, em casa)

Faça isso antes de chegar. Na sala não vai dar tempo, e o Wi-Fi de evento costuma ser lento.

### 1. Conta e app

- [ ] Conta no Claude com plano **Pro** (ou superior) ativo. O plano gratuito não tem limite de uso suficiente para o workshop.
- [ ] **Claude Desktop** instalado e com login feito: https://claude.ai/download. Quem usa Linux pode usar pelo navegador, em https://claude.ai.

### 2. Ativar as configurações

No Claude, abra **Configurações → Capacidades** (Settings → Capabilities) e ative:

- [ ] **Artefatos** (Artifacts)
- [ ] **Execução de código e criação de arquivos** (Code execution and file creation). As skills dependem disso.

### 3. Instalar a skill do workshop

A skill é o que vai conduzir você por cada etapa no dia.

1. Baixe o arquivo da skill: abra [`product-engineering-workshop.zip`](product-engineering-workshop.zip) e clique no botão de download (**Download raw file**, o ícone de seta para baixo à direita). **Não descompacte.**
2. No Claude, vá em **Configurações → Capacidades → Skills** e clique em **Enviar skill** (Upload skill).
3. Escolha o `.zip` e confirme que a skill **product-engineering-workshop** aparece ativada na lista.

**Não encontrou a opção de skills?** Use o plano B: crie um **Projeto** no Claude chamado "Workshop TDC", cole o conteúdo de [`instrucoes-projeto.md`](instrucoes-projeto.md) nas instruções do projeto e faça o upload dos arquivos da pasta `skill/product-engineering-workshop/references/` no conhecimento do projeto. No dia, trabalhe sempre dentro desse projeto.

### 4. Testar

Abra uma conversa nova e digite:

```
começar
```

Se o Claude perguntar em quem você está pensando, está tudo certo. Pode fechar a conversa.

### 5. Opcional

- Pense numa **ideia pequena**: um problema seu ou de alguém próximo que caiba numa tela. Se não tiver, no dia tem um [cardápio de ideias](skill/product-engineering-workshop/references/cardapio.md).
- Deixe o **celular** à mão: você vai usá-lo para testar o seu produto publicado.

Dá para fazer o workshop inteiro sozinho. Se quiser trocar ideia ou testar com alguém do lado, ótimo, mas nenhuma etapa depende disso.

---

## No dia: o passo a passo

Abra **uma conversa nova** no Claude e mantenha a mesma conversa do começo ao fim. O cronômetro no telão marca cada etapa.

| Etapa | Tempo | O que digitar no Claude | O que você entrega |
|---|---|---|---|
| 1 · Problema | 3 min | `começar` | Uma frase: "[quem] sofre com [o quê]" |
| 2 · Spec | 8 min | `etapa 2` | A spec de uma página |
| 3 · Plano | 21 min (com a 4) | `etapa 3`, leia, corte e digite `aprovado` | O plano aprovado |
| 4 · Construir | (dentro dos 21 min) | Peça ajustes, um por vez | O produto funcionando |
| 5 · Revisão | 10 min + 5 de ajustes | `etapa 5` | 2 ajustes aplicados |
| 6 · Publicar | 8 min | `etapa 6` | O link público, testado no celular |
| 7 · Medir | 3 min | `etapa 7` e depois `kit` | O plano de medição |

### Comandos

| Digite | Para quê |
|---|---|
| `começar` | Começa do zero (etapa 1) |
| `etapa 2` … `etapa 7` | Vai para a etapa |
| `travei` | Algo quebrou, ficou complicado, não sabe o que pedir ou quer voltar uma versão |
| `status` | Mostra o que já entregou e o que falta |
| `kit` | Junta spec, link e plano de medição num texto para o portfólio |

Se não resolver, levante a mão.

### Como saber que cada etapa terminou

- **Etapa 1:** você tem uma frase com uma pessoa específica e uma tarefa que dá trabalho.
- **Etapa 2:** a spec tem pelo menos 3 itens em "fica de fora" e uma métrica com número e prazo.
- **Etapas 3 e 4:** o fluxo principal funciona do começo ao fim, e o Claude marcou os critérios de aceite.
- **Etapa 5:** você tem a lista de achados (do Claude e do seu teste de uso) e aplicou no máximo 2 ajustes.
- **Etapa 6:** o link abre numa aba anônima e o botão "Isso te ajudou?" aparece no rodapé.
- **Etapa 7:** o plano de medição está preenchido e você tem o texto do `kit` para guardar.

---

## Problemas comuns

| Problema | O que fazer |
|---|---|
| O Claude não reconhece `começar` | A skill não está ativa. Confira em Configurações → Capacidades → Skills ou use o plano B (Projeto com `instrucoes-projeto.md`). Último recurso: cole o conteúdo de [`instrucoes-projeto.md`](instrucoes-projeto.md) como primeira mensagem da conversa. |
| O produto não aparece ao lado da conversa | Ative **Artefatos** em Configurações → Capacidades. |
| O upload da skill dá erro | Confirme que enviou o `.zip` sem descompactar e que **Execução de código** está ativada. |
| Atingi o limite de uso | Espere o horário de reset indicado pelo Claude ou continue em claude.ai pelo celular. Termine em casa se precisar: as etapas continuam funcionando. |
| O link publicado não abre em aba anônima | O artefato não foi publicado, só copiado. Use a opção de publicar do artefato e copie o link público. |
| Ficou grande demais e não sai do lugar | `travei` → "ficou complicado". O Claude corta o que não está em "entra" na spec. |

## Depois do workshop

Daqui a 7 dias, abra o plano de medição, olhe os dados e decida se vale continuar, ajustar ou parar.

### Próximo passo: levar o produto para o GitHub

Hoje o Claude publicou o produto por você. Quando ele passar a ter gente usando todo dia, cada mudança deve seguir este caminho:

1. **Branch:** uma cópia para mexer sem quebrar o que está no ar.
2. **Commit:** cada mudança salva, com uma mensagem dizendo o quê e por quê.
3. **Pull request:** o pedido para juntar a mudança na versão oficial. Alguém, ou um agente, revisa.
4. **Merge na main:** aprovado, entra na versão oficial.
5. **Deploy:** um serviço como a Vercel publica sozinho a partir da main.

Para começar: crie uma conta em https://github.com, leia o guia https://docs.github.com/pt/get-started e peça ao Claude Code para abrir o seu primeiro pull request junto com você.

## Arquivos

- [`product-engineering-workshop.zip`](product-engineering-workshop.zip): a skill para instalar
- [`instrucoes-projeto.md`](instrucoes-projeto.md): plano B, se a opção de skills não aparecer
- [`skill/product-engineering-workshop/references/modelos.md`](skill/product-engineering-workshop/references/modelos.md): modelos de spec e de plano de medição, com exemplo
- [`skill/product-engineering-workshop/references/checklist-revisao.md`](skill/product-engineering-workshop/references/checklist-revisao.md): checklist da revisão
- [`skill/product-engineering-workshop/references/cardapio.md`](skill/product-engineering-workshop/references/cardapio.md): cardápio de ideias
