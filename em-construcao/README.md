# Página "em construção"

Página temporária publicada em <https://vitorrosadev.github.io/> enquanto o portfólio novo não fica pronto.

É um único arquivo, [index.html](index.html), com HTML, CSS e JavaScript puros. Não tem build, dependências nem arquivos de áudio ou fontes externas.

## O que ela faz

- Monta "EM CONSTRUÇÃO" com blocos, desenhados em `<canvas>`.
- Pendura uma bola de demolição: dá para arrastar, clicar ou tocar para arremessar, ou usar o botão **Demolir**.
- Os blocos derrubados viram montes de entulho e a obra se reconstrói sozinha.
- Sem interação, a bola faz uma demonstração alguns segundos depois de a página abrir.
- Toca efeitos sonoros e uma música em estilo 8 bits.
- Mantém os links de GitHub, LinkedIn, e-mail e o currículo.

## Áudio

Tudo é sintetizado na hora com a Web Audio API.

| Botão | Controla |
| --- | --- |
| **Efeitos** | pancada, assobio da bola, entulho, notas da reconstrução e acorde final |
| **Música** | trilha original de 16 compassos, em loop de 27 segundos |

- Cada botão mexe apenas no próprio canal.
- O navegador só libera áudio depois de um gesto. Por isso os dois botões começam desligados.
- Se o primeiro gesto for na bola ou em **Demolir**, os dois canais ligam, respeitando o que a pessoa desligou em outra visita.
- Se o primeiro gesto for em um dos botões, liga só aquele canal.
- A escolha fica no `localStorage` (`obra-som` e `obra-musica`).
- O áudio pausa quando a aba fica escondida.

## Onde ajustar

| Quero mudar | Onde, no `index.html` |
| --- | --- |
| Texto em blocos | `lines`, na função `sampleText` |
| Cores dos blocos | `PALETTE` (`stops`) |
| Tempo até reconstruir | `REBUILD_AFTER` |
| Peso da bola e rigidez da corda | `GRAVITY` e `STIFF` |
| Notas da música | `bars`, dentro de `SONG` (nota, `-` sustenta, `.` silêncio; 8 colcheias por compasso) |
| Andamento | `stepTime` (o `142` são as batidas por minuto) |
| Volume da música | `MUSIC_VOLUME` |

Com `prefers-reduced-motion` ativo, a página não faz a montagem animada, a demonstração automática nem o tremor.

## Rodar localmente

Na raiz do repositório:

```powershell
python -m http.server 4178 --bind 127.0.0.1 --directory em-construcao
```

Depois abra <http://localhost:4178/>. O favicon e o currículo só são copiados no deploy, então localmente esses dois links não respondem.

## Deploy

O GitHub Pages publica a raiz do branch `gh-pages`. Rode na raiz do repositório, um comando de cada vez:

```powershell
git clone --branch gh-pages --single-branch https://github.com/VitorRosaDev/vitorrosadev.github.io.git "$env:TEMP\gh-pages"
```

```powershell
Copy-Item em-construcao\index.html, public\favicon.ico, src\assets\pdfs\Vitor-Rosa.pdf "$env:TEMP\gh-pages" -Force
```

```powershell
git -C "$env:TEMP\gh-pages" add -A
```

```powershell
git -C "$env:TEMP\gh-pages" commit -m "deploy: atualiza a página em construção"
```

```powershell
git -C "$env:TEMP\gh-pages" push origin gh-pages
```

```powershell
Remove-Item -Recurse -Force "$env:TEMP\gh-pages"
```

## Voltar ao portfólio antigo

O último deploy do portfólio é o commit `f66cdf7`. Os comandos abaixo criam um commit novo com aquele conteúdo, sem apagar o histórico:

```powershell
git fetch origin gh-pages
```

```powershell
git push origin "$(git commit-tree 'f66cdf7^{tree}' -p origin/gh-pages -m 'deploy: restaura o portfólio'):refs/heads/gh-pages"
```

## Não testado

- Em um celular real (o layout foi conferido em tela emulada).
- Com `prefers-reduced-motion` ativo.
