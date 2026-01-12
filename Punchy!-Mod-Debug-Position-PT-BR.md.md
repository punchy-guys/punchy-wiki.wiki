[🇺🇸 English](Punchy!-Mod-Debug-Position-EN-US.md) | [🇧🇷 Português](Punchy!-Mod-Debug-Position-PT-BR.md) | [🇪🇸 Español](Punchy!-Mod-Debug-Position-ES-ES.md)

# Tutorial de debug position e tuning

Este guia explica como ativar o debug position e como usar os atalhos para ajustar itens e braços dentro do jogo.

## 1. Ativar debug position

Use o comando abaixo para alternar o modo.
`/punchy debugposition`

Quando o debug position esta desligado, os atalhos nao funcionam.

## 2. O que voce pode editar

O sistema tem contexto e especificidade.

Contextos:
* Transform do item
* Transform do braco
* Arm mesh do Punchy
* Proxies de chest, fluid e enchant particle

Especificidade:
* Grupo por ToolKind
* Item especifico
* Global

A mensagem na tela mostra alvo, selecao, mao, modo e eixo atuais.

## 3. Atalhos padrao

Esses atalhos ficam na categoria Punchy Tuning e podem ser remapeados.

Navegacao:
* Alternar contexto: `INSERT`
* Alternar especificidade: `PAGE UP`
* Trocar tipo ou grupo: `HOME`
* Alternar mao: `PAGE DOWN`

Modo de ajuste:
* Alternar modo: `DELETE`
* Alternar eixo: `END`
* Definir eixo direto: `NUMPAD 4`, `NUMPAD 5`, `NUMPAD 6`

Aplicar ajuste:
* Aumentar valor: `UP ARROW`
* Diminuir valor: `DOWN ARROW`
* Segure `Sprint` para 5x
* Segure `Shift` para 0.2x

Salvar e resetar:
* Salvar tuning: `F6`
* Resetar alvo atual: `R`
* Espelhar alvo atual: `F8`

## 4. Detalhes de contexto

* `ITEM` ajusta o item.
* `ARM` ajusta o braco.
* `ARM MESH` ajusta apenas a malha do braco, sem mover o item.
* `CHEST PROXY`, `FLUID PROXY` e `ENCHANT PROXY` ajustam renders especiais.

## 5. Detalhes de especificidade

* `GROUP` aplica ao ToolKind inteiro.
* `SPECIFIC` aplica ao item que voce esta segurando.
* `GLOBAL` aplica a todos.

No modo `ARM SPECIFIC`, pressionar `HOME` muda o `armKind` do item que voce esta segurando.

## 6. Salvar e exportar

`F6` salva em `config/punchy/punchy_tuning.json`.

Ele tambem grava `config/punchy/creator_tuning_helper.json`, que contem apenas mudanças de `item` e `itemSpecific` desta sessao. Esse arquivo ja esta pronto para colar no compat do resource pack.

Se voce ajustou arm mesh ou proxies, copie esses blocos do `punchy_tuning.json`.

## 7. Dicas

* Use `F3 + T` para recarregar o resource pack depois de editar JSON.
* O modo de pivot so funciona para itens.
* As mensagens na tela ajudam a confirmar o alvo atual.
