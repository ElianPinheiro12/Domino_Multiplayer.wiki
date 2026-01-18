##  Dev 1: Backend Game Engineer (Engenheiro de Regras)

**Missão:**  
Garantir a integridade da partida. Atua exclusivamente na matemática e na lógica do jogo em Python, sem envolvimento com HTML ou comunicação via sockets.

**Responsabilidade Principal:**  
- Classe `DominoGameMultiplayer` (`game.py`)

**Meta:**  
- Implementar regras complexas do dominó, incluindo:
  - Jogo trancado  
  - Contagem de pontos  
  - Validação de **bucha**

---

##  Dev 2: Network & Systems Engineer (Engenheiro de Redes)

**Missão:**  
Gerenciar conexões, salas e o fluxo de dados, realizando a integração entre o frontend e o backend.

**Responsabilidade Principal:**  
- Rotas do Flask  
- Eventos do Socket.IO (camada servidor em `game.py`)  
- Gerenciamento de conexão e desconexão (`main.js` – lógica)

**Meta:**  
- Desenvolver um sistema de lobby robusto, com suporte a:
  - Entrada e saída de jogadores  
  - Modo espectador  
  - Reconexão automática em caso de queda de internet  

---

## 🎨 Dev 3: UI/UX Engineer (Engenheiro de Interface)

**Missão:**  
Projetar e implementar todos os elementos de interface que não fazem parte direta da mesa de jogo.

**Responsabilidade Principal:**  
- `index.html`  
- `style.css`  
- Modal de escolha de lado  
- Barra de Status (HUD)  
- Tela de Login  

**Meta:**  
- Assegurar uma experiência de usuário fluida e intuitiva, com foco em:
  - Animações de entrada  
  - Responsividade mobile  
  - Design consistente dos botões e feedback visual  


## 🖼️ Dev 3: Gameplay Renderer (Renderizador de Mesa)

**Missão:**  
Responsável por materializar o jogo na tela, focando exclusivamente no ambiente visual onde as peças são renderizadas.

**Responsabilidade Principal:**  
- `ui.js` (função `renderGame`)  
- Lógica de posicionamento das peças (coordenadas X/Y)  
- Controle de câmera (`camera.js`)

**Meta:**  
- Garantir que a “cobra” do dominó seja desenhada corretamente, realizando dobras automáticas ao atingir os limites da mesa.

---

