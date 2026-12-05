# pensamento-critico

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Raciocínio e decisão**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Lógica, modelos mentais e pensamento crítico para decisão: estruturar o problema, escolher o modelo mental, nomear o viés, separar causa de correlação, análise falsificável. Traz pré-mortem e revisão por três leitores.

**Quando usar.** Use para "me ajuda a decidir", "estrutura esse problema", "trade-off", "causa ou correlação?", "que viés é esse", "mental model", "primeiros princípios", "esse dado prova?", "o que pode dar errado", "critica o argumento deste documento".

**Quando não usar.** NÃO use para persuadir em copy (`marketing-psychology`), rodar experimento (`ab-testing`), revisar texto ou tom (`copy-editing`) nem aposta grande e difícil de desfazer (`simulacao-de-consequencia`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Descreva a decisão ou o documento e o que está em jogo, com os números que tiver.
2. Peça o protocolo certo: estruturar o problema, pré-mortem ou revisão por três leitores.
3. Responda às objeções antes da reunião; a skill separa fato, hipótese e convenção herdada.
4. Decida você: a skill reduz o ponto cego, não decide.

## Exemplo

**Pedido ao agente:**

> Vou trocar o nosso fornecedor de e-mail por um mais barato em uma clínica veterinária de Luanda. Faz o pré-mortem.

**O que você recebe:**

Cinco modos de falha ordenados por custo (entregabilidade cai, migração de lista, efeito colateral na reputação do domínio, suporte, contrato), sinal de alerta de cada um, ação preventiva e uma decisão de corte: o que faria cancelar a troca.

## O que vem no repositório

```
SKILL.md
references/
  exemplos-de-aplicacao.md
  interface.md
  pre-mortem.md
  revisao-por-tres-leitores.md
```

## Configuração

## Contexto do projeto

Esta skill é método puro: não depende de dado do seu negócio e não pede arquivo de contexto.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-pensamento-critico
cd skill-pensamento-critico
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `pensamento-critico` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`dados-e-metricas`](https://github.com/clubmartech/skill-dados-e-metricas)
- [`exigencia-de-evidencia`](https://github.com/clubmartech/skill-exigencia-de-evidencia)
- [`operacoes-marketing`](https://github.com/clubmartech/skill-operacoes-marketing)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`simulacao-de-consequencia`](https://github.com/clubmartech/skill-simulacao-de-consequencia)
- [`triagem-de-restricao`](https://github.com/clubmartech/skill-triagem-de-restricao)
- [`varredura-de-gargalos`](https://github.com/clubmartech/skill-varredura-de-gargalos)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
