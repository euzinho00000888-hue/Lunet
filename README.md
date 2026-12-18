<div align="center">

<img src="icone.png" width="140" alt="Ícone do Lunet">

# Lunet

**Um Pocket Code melhorado, com internet, Firebase, multiplayer, WebView, plugins e suporte a Scratch.**

Fork do [Catroid](https://github.com/Catrobat/Catroid) · Android 9+ · AGPL-3.0

</div>

> **Versão 0.2, experimental.** Faça backup dos seus projetos antes de usar.

## Recursos

- Tela inicial nova: projeto atual em destaque, atalhos, grade de projetos com miniaturas e busca
- Exportação para **HTML5**: o jogo vira uma pasta `.zip` (index.html, runtime e assets) ou um `.html` único, e roda em qualquer navegador
- 58 blocos novos, na categoria **Lunet**
- Importador de projetos do Scratch 3 (`.sb3`)
- Editor visual de cena
- Extensões e plugins em JavaScript
- Exportação para o [Cat The Builder](https://github.com/consler/Cat-The-Builder-App)
- Ícone novo e tema roxo

## Blocos

| Categoria | Blocos |
|---|---|
| Internet | GET, POST, PUT, DELETE, ler JSON, codificar URL, está online |
| WebView | abrir site, mostrar HTML, rodar JavaScript, posição e tamanho, mostrar, esconder, fechar |
| Firebase | conectar, salvar, ler, adicionar à lista, somar, apagar, criar conta, entrar |
| Multiplayer | entrar na sala, enviar e ler dado de jogador, listar jogadores, enviar e ler dado da sala, sair |
| Extensões | carregar `.js` de URL, carregar código, chamar função |
| Extras | aviso na tela, copiar, compartilhar, salvar e carregar, data e hora, Base64, SHA-256, ID único, tempo em ms |
| Texto e matemática | MAIÚSCULAS, minúsculas, tirar espaços, trocar, pegar parte, limitar, interpolar, distância, inteiro aleatório |
| JSON | definir valor, tamanho |
| Aparelho | vibrar, abrir link, bateria, info do aparelho, manter tela ligada |

Blocos que devolvem algo guardam o resultado numa variável. Se der erro, a variável começa com `erro:`.

## Compilando

O APK é compilado pelo GitHub Actions. O workflow baixa o Catroid, aplica o `lunet.patch` e gera o app.

No Termux:

```sh
termux-setup-storage
pkg install git gh unzip
gh auth login -s workflow

unzip ~/storage/downloads/lunet-kit.zip -d ~
cd ~/lunet-kit
git config --global user.name  "seu nome"
git config --global user.email "seu@email"
git init -b main
git add -A
git commit -m "Lunet 0.1"
gh repo create Lunet --private --source=. --push
```

Depois abra **Actions > Compilar Lunet** e baixe o **Lunet-APK** em *Artifacts*.
Se o build falhar, o motivo fica no artifact **erros**.

## Como usar

| Quero | Onde |
|---|---|
| Usar os blocos novos | Adicionar bloco > **Lunet** |
| Importar do Scratch | Lista de projetos > menu > **Importar Scratch (.sb3)** |
| Instalar um plugin | Lista de projetos > menu > **Plugins Lunet** |
| Posicionar os atores | Opções do projeto > **Editor visual de cena** |
| Gerar o APK do meu jogo | Opções do projeto > **Gerar APK com Cat The Builder** |

## Exemplos

### Multiplayer

1. `Firebase: conectar` com a URL do seu Realtime Database
2. `Multiplayer: entrar na sala` com sala `sala1` e nome `ana`
3. `Multiplayer: enviar meu dado` com chave `x` e valor `120`
4. No outro celular, `Multiplayer: ler dado de` com jogador `ana` e chave `x`

Configure as Rules do seu banco antes de publicar o jogo.

### Plugin

Crie um `meuplugin.js`:

```js
function dano(vida, ataque) {
  return Math.max(0, vida - ataque);
}
```

Instale em **Plugins Lunet** e use o bloco `Extensão/plugin: chamar função`
com função `dano` e argumentos `[100, 30]`. O resultado é `70`.

### Scratch

A pasta [`exemplos/`](exemplos) tem 3 projetos para testar o importador, vindos de
[hacktronics/scratch-projects](https://github.com/hacktronics/scratch-projects).

## Exportar para HTML5

Abra o projeto, vá em opções do projeto e toque em **Exportar como jogo HTML5 (Lunet)**. Dá pra testar na hora ou salvar. A opção principal gera um `.zip` com `index.html`, `runtime.js`, `project.js` e a pasta `assets/` (imagens e sons); a outra gera um `.html` único com tudo embutido. Para publicar, suba o conteúdo do zip no GitHub Pages ou Netlify.

Funciona: movimento, aparência, balões, sons, laços, condições, variáveis, listas, mensagens, clones, toque na tela e todos os blocos do Lunet (no navegador, Internet, Firebase e multiplayer usam `fetch`; podem exigir CORS liberado). Blocos fora dessa lista são ignorados e aparecem num aviso depois de gerar.

## Limitações

- O HTML5 não tem sensores, Bluetooth, câmera, desenho com caneta, colisão entre objetos nem Meus Blocos. Só a primeira cena é exportada.

- O importador `.sb3` é parcial: não converte Meus Blocos, tecla pressionada, "tocando em", efeitos nem extensões do Scratch. Ele mostra o que ficou de fora.
- O multiplayer usa requisições HTTP: serve para jogos de turno, chat e placar, não para ação em tempo real.
- Funções de plugins e extensões precisam ser síncronas.
- O Cat The Builder empacota o Pocket Code original, então blocos do Lunet não funcionam no APK gerado por ele.

## Estrutura

```
.github/workflows/build.yml   compila o APK
lunet.patch                   todas as mudanças sobre o Catroid (inclui o runtime HTML5 em assets/lunet/)
exemplos/                     projetos .sb3 para teste
icone.png                     ícone do app
```

## Créditos e licença

Baseado no [Catroid](https://github.com/Catrobat/Catroid), do Catrobat Team.
Distribuído sob a mesma licença, [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html).
O Lunet não é um projeto oficial do Catrobat.
