# Duelis TV

Aplicação web estática para organizar e reproduzir listas de canais fornecidas pelo utilizador.

## Versão
0.1.1 — primeira publicação HTML.

## Funcionalidades
- Importação de ficheiros M3U/M3U8.
- Leitura de nomes, categorias e logótipos da lista.
- Pesquisa, categorias e favoritos (favoritos mantêm-se no estado desta sessão).
- Leitor de streams HLS com Hls.js.
- Timeout de carregamento de 18 segundos e botão de repetição.
- Importação da última lista M3U guardada no IndexedDB deste navegador.
- Formulário de ligação Xtream Codes (depende de CORS autorizado pelo serviço).

## Publicação
O site é estático e pode ser servido pelo GitHub Pages. Em Settings → Pages, selecionar **GitHub Actions** como origem. O workflow `.github/workflows/pages.yml` publica automaticamente cada atualização na branch `main`.

Endereço esperado: https://efraaimm.github.io/Duelis-TV/

## Privacidade e limitações
- O repositório é público: nunca adicionar nomes de utilizador, palavras-passe, listas privadas ou URLs de acesso pessoais ao código.
- A ligação Xtream corre no navegador; o servidor do fornecedor tem de permitir pedidos cross-origin (CORS). Não se contorna essa restrição.
- Algumas transmissões públicas podem estar offline, geobloqueadas, exigir cabeçalhos específicos ou utilizar codecs não suportados pelo navegador.
- A lista M3U importada é guardada localmente no IndexedDB do navegador, não no GitHub.
- Esta versão não contém canais nem fornece serviço de televisão; o utilizador adiciona fontes a que tem autorização de acesso.

## Android
O projeto está separado em HTML/CSS/JavaScript para permitir futura embalagem como APK com Capacitor ou uma solução PWA/TWA. A publicação atual é a versão web.
