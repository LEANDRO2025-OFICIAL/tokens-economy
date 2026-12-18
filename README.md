<div align="center">

# tokens-economy

**Corte o gasto de tokens do Claude Code sem perder qualidade: respostas densas, leitura em camadas, delegação barata e handoff entre sessões.**

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](CHANGELOG.md)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-compatible-orange.svg)](https://code.claude.com/docs/en/skills)
[![No network](https://img.shields.io/badge/network-none-lightgrey.svg)](SECURITY.md)
[![Validar](https://github.com/LEANDRO2025-OFICIAL/tokens-economy/actions/workflows/validar.yml/badge.svg)](https://github.com/LEANDRO2025-OFICIAL/tokens-economy/actions/workflows/validar.yml)

[English](README.en.md) · [Instalar / Install](#instalação-em-um-comando) · [SKILL.md](skills/tokens-economy/SKILL.md)

</div>

---

## O que resolve

- Respostas cheias de preâmbulo, recapitulação e despedida que você paga em token de saída.
- Agente que lê o arquivo inteiro quando 3 linhas bastavam (token de entrada).
- Subagentes que herdam o histórico todo e multiplicam o custo.
- Sessões longas que perdem o fio: o HANDOFF preserva o que você decidiu.

## Antes e depois

Pedido: "por que o teste de login falha?"

**Antes** (resposta típica):
> Claro! Vou analisar o problema. Você quer entender por que o teste de login está falhando. Depois de olhar o código, acredito que talvez o problema seja o token expirado... Resumindo, o que fiz foi...

**Depois** (com a skill):
> Causa: `auth.test.ts:42` usa token fixo expirado. ∴ gerar token no `beforeEach`.
> CHECK: `npm test auth` → 12 passed.

*Exemplo ilustrativo de formato, não é medição. Para medir no seu caso, veja a seção 11 do SKILL.md.*

## Instalação em um comando

Escolha uma opção. Nenhuma baixa nada além deste repositório.

**Opção A: plugin do Claude Code (marketplace)**

```
/plugin marketplace add LEANDRO2025-OFICIAL/tokens-economy
/plugin install tokens-economy@ls-agi-tokens-economy
```

Pela linha de comando: `claude plugin marketplace add LEANDRO2025-OFICIAL/tokens-economy` e `claude plugin install tokens-economy@ls-agi-tokens-economy`. Como plugin, a skill aparece com o prefixo do plugin (`/tokens-economy:tokens-economy`), e o Claude também a aciona pelo gatilho da descrição.

**Opção B: script (Linux e macOS)**

```bash
git clone https://github.com/LEANDRO2025-OFICIAL/tokens-economy.git && cd tokens-economy && ./install.sh
```

**Opção B: script (Windows, PowerShell)**

```powershell
git clone https://github.com/LEANDRO2025-OFICIAL/tokens-economy.git; cd tokens-economy; powershell -ExecutionPolicy Bypass -File .\install.ps1
```

O script copia `skills/tokens-economy` para `~/.claude/skills/tokens-economy`. É idempotente (pode rodar várias vezes), não usa sudo, não usa rede e faz backup de uma cópia anterior que não seja dele.

Opções: `--dry-run` (só mostra), `--dir DIR` (outra pasta de skills), `--uninstall` (desinstala). Windows: `-DryRun`, `-Dir`, `-Uninstall`.

**Opção C: instalação manual (sem rodar script)**

```bash
mkdir -p ~/.claude/skills/tokens-economy
cp -R skills/tokens-economy/. ~/.claude/skills/tokens-economy/
```

Windows (PowerShell): `New-Item -ItemType Directory -Force $HOME\.claude\skills\tokens-economy; Copy-Item -Recurse -Force skills\tokens-economy\* $HOME\.claude\skills\tokens-economy`

Para desinstalar manualmente, apague a pasta `~/.claude/skills/tokens-economy`. Reinicie o Claude Code ou abra uma nova sessão para carregar a skill.

## Uso passo a passo

1. Instale (acima) e abra o Claude Code.
2. Confira que a skill carregou: ela deve aparecer na lista de skills do Claude Code.
3. Use um destes comandos ou prompts:

1. **`tokens-economy`**
   Ativa o modo. O agente confirma em 1 linha: "tokens-economy ativo".
2. **`/scout onde fica o upload de arquivos`**
   Busca por índice (grep) e devolve até 15 linhas com âncoras arquivo:linha, sem abrir arquivos inteiros.
3. **`/handoff`**
   Gera o bloco FEITO / DECIDIDO / ABERTO / ÂNCORAS para continuar numa sessão nova sem o histórico.

4. Leia o checklist no fim da tarefa e, se preferir, ajuste o `SKILL.md` ao seu fluxo (é um arquivo de texto).

## Perguntas frequentes

**Funciona fora do Claude Code?**
O formato SKILL.md é de Claude Code. No chat do claude.ai a skill pode ser usada como instrução colada (veja a seção 13 do SKILL.md), mas sem subagentes.

**A economia é garantida?**
Não. As faixas de redução do método original são estimativas não medidas. Compare com e sem a skill (seção 11 do SKILL.md).

**Piora a qualidade da resposta?**
A compressão vale para trabalho técnico. Para texto que um humano externo vai ler, a skill manda desligar as seções de compressão.

**Preciso de outra skill?**
Não. Há uma seção opcional de multiagente que usa uma skill de workflow, se você tiver. Sem ela, o resto funciona igual.

**Como desativo?**
Diga "desligar tokens-economy" na sessão, ou desinstale com `./install.sh --uninstall`.

## Segurança

- **O que faz:** a skill é só texto (`SKILL.md`) que instrui o agente. Os instaladores só copiam arquivos deste repositório para `~/.claude/skills/`.
- **O que não faz:** não faz chamada de rede, não tem telemetria, não pede nem envia segredos, não usa sudo, não instala pacotes.
- **Boa prática:** leia o `SKILL.md` e o `install.sh` antes de rodar. Uma skill é instrução para o agente, e por isso pode carregar prompt injection se vier de fonte não confiável.
- Vulnerabilidades: veja [SECURITY.md](SECURITY.md).

## Créditos e licenças

O bloco de código enxuto (seção 4A) é inspirado no método do **Ponytail** (https://github.com/DietrichGebert/ponytail), licença MIT, Copyright (c) 2026 DietrichGebert. Texto da licença em [NOTICE.md](NOTICE.md).

Licença do repositório: MIT, Copyright (c) 2026 LS AGI Brasil. Veja [LICENSE](LICENSE).

## Como contribuir

Issues e pull requests são bem-vindos. Veja [CONTRIBUTING.md](CONTRIBUTING.md) e os modelos de issue. O histórico de versões está no [CHANGELOG.md](CHANGELOG.md).

## Gostou? Dê uma estrela

Se a skill economizou seu tempo, uma estrela no repositório ajuda outras pessoas a encontrá-la. Conte nos issues como você a usa.

⭐ **[Dar uma estrela](https://github.com/LEANDRO2025-OFICIAL/tokens-economy)**

<sub>Mantido pela LS AGI Brasil.</sub>
