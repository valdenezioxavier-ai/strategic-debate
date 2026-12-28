# Strategic Debate

**Português** · [English](#english)

Uma segunda opinião para decisões de produto, jogos e software. Cole uma ideia ou a resposta de outra IA. A skill identifica a premissa mais frágil, compara uma alternativa e cria um teste que pode mudar a decisão.

## Como usar

Copie a pasta `strategic-debate` deste repositório para o diretório de skills do projeto. Confira o caminho final e abra uma nova conversa no projeto.

| Ferramenta | Caminho final | Comando |
| --- | --- | --- |
| Codex | `.agents/skills/strategic-debate/SKILL.md` | `$strategic-debate` |
| Claude Code | `.claude/skills/strategic-debate/SKILL.md` | `/strategic-debate` |

Depois do comando, cole a proposta. Para continuar, leve a resposta ao outro assistente e traga a réplica. A troca é manual. Remova dados privados antes de compartilhar. A skill contém apenas instruções em Markdown.

## Exemplo de uma rodada

> $strategic-debate Temos dois dias. Queremos construir dez mapas para que as pessoas joguem uma segunda partida.

**Parecer:** teste um mapa com duas rotas. A ideia de dez mapas pressupõe que a falta de variedade seja o motivo da saída. Se a primeira partida for confusa, multiplicar mapas aumenta o trabalho e mantém o problema.

**Teste exploratório:** convide cinco pessoas para jogar sem dicas. Registre quantas iniciam outra rodada por vontade própria e experimentam a outra rota. Se pelo menos três fizerem as duas coisas, prototipe o segundo mapa. Caso contrário, observe onde desistiram antes de expandir. Esse limite é uma proposta para o teste.

**Resposta para levar ao outro assistente**

> Temos dois dias para testar se a variedade incentiva outra partida. Proponho um mapa com duas rotas. Qual comportamento mostraria que essa hipótese está errada? Sugira um teste melhor com o mesmo prazo e explique o que mudaria sua decisão.

## English

Turn an idea or another assistant's answer into a decision, a counterargument and a small experiment. The skill responds in your language.

Copy the `strategic-debate` folder into your project's `.agents/skills/` for Codex or `.claude/skills/` for Claude Code. Start a fresh session. Use the command in the table above followed by your proposal.

> $strategic-debate We have two days. Should we build ten maps to encourage a second round?

Expect a recommendation, the assumption most likely to change it, a cheaper alternative, a proposed test and a reply to paste into the other assistant. Bring back the response to review what changed. There is no automatic connection between assistants.

## Referências / References

[Codex skills](https://developers.openai.com/codex/skills) · [Claude Code skills](https://code.claude.com/docs/en/skills)
