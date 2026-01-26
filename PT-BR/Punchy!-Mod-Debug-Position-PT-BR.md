<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Resource-Pack-Compatibility-Guide-PT-BR">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Specific-Animation-&-More-Tuning-System-PT-BR">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
[🇺🇸 English](Punchy!-Mod-Debug-Position-EN-US.md) | [🇧🇷 Português](Punchy!-Mod-Debug-Position-PT-BR.md) | [🇪🇸 Español](Punchy!-Mod-Debug-Position-ES-ES.md)

# Tutorial de debug position e tuning

Esta pagina mostra como ativar o debug position e como ajustar itens e bracos no jogo.

## 1. Ativar debug position
Use este comando no chat:
```
/punchy debugposition
```
Se o debug position estiver desligado, os atalhos nao fazem nada.

## 2. O que voce pode editar
Voce pode editar tres contextos:
* Transform do item
* Transform do braco
* Arm mesh do braco

Voce tambem escolhe a especificidade:
* Grupo por ToolKind
* Item especifico
* Valores globais

O texto na tela mostra alvo, mao, modo e eixo atuais.

## 3. Atalhos padrao
Voce pode mudar em Controles na categoria Punchy Tuning.

Navegacao
* Alternar contexto: `INSERT`
* Alternar especificidade: `PAGE UP`
* Trocar tipo ou grupo: `HOME`
* Alternar mao: `PAGE DOWN`

Modo de ajuste
* Alternar modo: `DELETE`
* Alternar eixo: `END`
* Definir eixo direto: `NUMPAD 4`, `NUMPAD 5`, `NUMPAD 6`

Aplicar mudancas
* Aumentar valor: `UP ARROW`
* Diminuir valor: `DOWN ARROW`
* Segure Sprint para 5x
* Segure Shift para 0.2x

Salvar e resetar
* Salvar tuning: `F6`
* Resetar alvo atual: `R`
* Espelhar alvo atual: `F8`

## 4. Como os contextos funcionam
* ITEM move o item.
* ARM move o braco e o item acompanha.
* ARM MESH move apenas a malha do braco e nao move o item.

## 5. Como a especificidade funciona
* GROUP aplica para um ToolKind inteiro ou um grupo custom.
* SPECIFIC aplica apenas ao item na sua mao.
* GLOBAL aplica para tudo.

No modo ARM SPECIFIC, pressionar `HOME` muda o armKind do item na mao.

## 6. Salvar e exportar
Pressione `F6` para salvar em:
`config/punchy/punchy_tuning.json`

O Punchy tambem cria:
`config/punchy/creator_tuning_helper.json`

Esse arquivo contem apenas `item` e `itemSpecific`. Voce pode colar direto no compat do resource pack.

Se voce editou arm mesh, copie esses trechos do `punchy_tuning.json`.

## 7. Dicas
* Use `F3 + T` para recarregar o resource pack depois de editar JSON.
* O modo pivot afeta apenas o item.
* O texto na tela ajuda a confirmar o alvo atual.
