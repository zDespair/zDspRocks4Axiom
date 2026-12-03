# Controles

![Teclas](images/features/keys-pt.png)

| Tecla / ação | O que faz |
|---|---|
| Botão direito | Cria o preview onde você clicou. Se já existir um, ele vai para lá. |
| Enter | Coloca o preview (e todas as formações esperando, no Deferred Placement). |
| Delete | Cancela o preview. No Deferred Placement remove a que você está editando e volta para a anterior. |
| Ctrl+Z | Desfaz, como qualquer edição do Axiom. |
| Arrastar o gizmo (esquerdo) | Setas / cubo do meio movem, anéis giram. |
| Setas | Movem em X / Z. |
| Page Up / Page Down | Sobe / desce. |
| Shift + tecla de mover | Move 5 vezes mais. |
| R / T / Y | Gira yaw / pitch / roll pelo Rotate Step (15° por padrão). Com Shift gira ao contrário. |
| Clicar numa formação esperando | Só no Deferred Placement: clique (esquerdo ou direito) em cima dela para editar. A que está embaixo do cursor fica destacada. |
| Alt + botão direito | Só no Deferred Placement: seleciona a formação esperando mais perto do clique para editar. |
| Ctrl + clique num slider | Digita um valor exato (comportamento normal do ImGui). |

Algumas observações:

- As teclas só funcionam com o preview na tela e sem nenhum campo de texto ativo.
- Com **Face Player Direction** ligado, cada preview novo vira para onde você está olhando. Os sliders de Rotate somam por cima.
- Com **Follow Terrain** ligado, mover o preview para o lado reajusta as rochas ao chão do novo lugar. O mesmo vale para metaballs e erosão com **Adapt To Terrain**.
- **Place Without Confirmation** pula o preview: o clique direito já coloca. Aí o gizmo e o Deferred Placement não se aplicam.

![Rotate](images/features/rotation.png)
