# Lunet 0.1

Fork do Pocket Code (Catroid). Este kit tem o patch do Lunet e um workflow que baixa a Catroid,
aplica o patch e compila o APK no GitHub Actions.

## Compilar (Termux)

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

Depois: GitHub > repo Lunet > **Actions** > **Compilar Lunet** > espere ficar verde >
baixe **Lunet-APK** em *Artifacts*. Se ficar vermelho, baixe **erros** e mande o `erros.txt`.

## Onde está cada coisa

| Recurso | Onde |
|---|---|
| Blocos novos (40) | ao adicionar bloco > categoria **Lunet** |
| Importar Scratch | lista de projetos > menu de 3 pontos > **Importar Scratch (.sb3)** |
| Plugins | lista de projetos > menu de 3 pontos > **Plugins Lunet** |
| Editor de cena | opções do projeto > **Editor visual de cena** |
| Gerar APK do jogo | opções do projeto > **Gerar APK com Cat The Builder** |

## Blocos

- **Internet**: GET, POST, PUT, DELETE, ler JSON, codificar URL, está online
- **WebView**: abrir site, mostrar HTML, rodar JS, posição/tamanho, mostrar, esconder, fechar
- **Firebase** (Realtime Database): conectar, salvar, ler, adicionar à lista, somar, apagar, criar conta, entrar
- **Multiplayer**: entrar na sala, enviar/ler dado de jogador, listar jogadores, enviar/ler dado da sala, sair
- **Extensões**: carregar .js de URL, carregar código, chamar função
- **Extras**: aviso na tela, copiar, compartilhar, salvar/carregar no celular, data e hora, Base64, SHA-256

Os blocos com resultado guardam numa variável. Erros também vão pra ela, começando com `erro:`.

## Exemplos rápidos

**Multiplayer**
1. `Firebase: conectar` com a URL do seu Realtime Database
2. `Multiplayer: entrar na sala` sala `sala1`, nome `ana`
3. Para sempre: `enviar meu dado` x = posição X; `ler dado de` bia, x -> variável; fixar X na variável

Cada leitura é uma requisição HTTP: funciona bem pra jogo de turno, chat, placar.
Não é pra jogo de ação em tempo real. Configure as Rules do seu banco antes de publicar.

**Plugin** (`meuplugin.js`, instale em Plugins Lunet)
```js
function dano(vida, ataque) { return Math.max(0, vida - ataque); }
```
No jogo: `Extensão/plugin: chamar função` função `dano`, argumentos `[100, 30]` -> variável.
As funções precisam ser síncronas (sem `await`).

## Importador .sb3

Converte movimento, aparência, som, controle, eventos básicos, variáveis, listas, operadores e
parte da caneta. Ainda não converte: Meus Blocos, tecla pressionada, "tocando em", efeitos e
extensões (Arduino, LCD etc.). No fim ele mostra o que ficou de fora.

Em `exemplos/` tem 3 projetos do hacktronics/scratch-projects pra testar.

## Licença

A Catroid é AGPL-3.0, então o Lunet também é: se distribuir o APK, disponibilize o código
(este kit serve) e mantenha os créditos ao Catrobat Team.
