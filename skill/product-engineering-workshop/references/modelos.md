# Modelos

## Spec

```markdown
# Spec · [nome do produto]

**Problema:** [o que a pessoa faz hoje e onde dá trabalho]
**Para quem:** [uma pessoa específica]

**Entra (máx. 4):**
- …

**Fica de fora (mín. 3):**
- …

**Restrições:** [algo do mundo real que limita a solução, ou "nenhuma"]

**Critérios de aceite:**
- Quando eu [ação], [resultado esperado].

**Métrica:** [número] até [prazo].

**Formato:** um arquivo HTML (artefato do Claude), sem login, sem banco de dados, funciona no celular.
```

### Exemplo preenchido

```markdown
# Spec · Gerador de assinatura de e-mail

**Problema:** configurar a assinatura exige 6 passos manuais (baixar imagem, abrir link, copiar, colar no Gmail) e quase ninguém acerta de primeira.
**Para quem:** quem acabou de entrar na empresa.

**Entra:**
- Subir a própria foto
- Recorte automático em círculo
- Campos de nome, cargo e telefone
- Botão "copiar assinatura"

**Fica de fora:**
- Editor de layout
- Login
- Várias marcas
- App mobile

**Restrições:** o Gmail não mostra imagem embutida na assinatura; a foto precisa estar num link público.

**Critérios de aceite:**
- Quando eu colo a assinatura no Gmail, ela aparece igual para quem recebe.
- Quando eu abro no celular, todos os campos aparecem sem cortar.

**Métrica:** 8 de cada 10 pessoas novas com a assinatura certa até o fim da primeira semana.
```

## Plano de medição

```markdown
# Plano de medição · [nome do produto]

**Hipótese:** acredito que [público] vai [ação].
**Vou saber se:** [métrica] passar de [limiar] até [data].

**Sinais:**
1. Uso: [quantas pessoas abrem]
2. Conclusão: [quantas chegam ao fim do fluxo principal]
3. Problema: [o que indicaria que não está funcionando]

**Em 7 dias:** olhar os sinais e decidir se continuo, ajusto ou paro.
```

## Formulário

Formulário de feedback da turma (o facilitador preenche antes do evento):

```
LINK_DO_FORMULARIO = [cole aqui o link do Google Forms com o campo "produto" pré-preenchido]
PARAMETRO_PRODUTO  = [ex.: entry.123456789]
```

O botão deve abrir: `LINK_DO_FORMULARIO?usp=pp_url&PARAMETRO_PRODUTO=[nome do produto]`
