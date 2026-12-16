# Duoline

O Duoline mostra cada linha do texto ao lado da tradução. Se você colar uma letra de música, por exemplo, dá pra comparar os versos sem perder o lugar.

## Rodar localmente

Com Node.js 18 ou superior, basta clonar o projeto e iniciar o servidor. Ele usa só módulos nativos do Node.

```sh
git clone https://github.com/tez404/Duoline.git
cd Duoline
npm start
```

Abra http://localhost:3000. Para trocar a porta, defina `PORT` antes de iniciar o servidor. No Windows, `start-duoline.bat` também abre o navegador assim que o servidor está pronto.

## Onde mexer

A interface, os estilos e a lógica de tradução ficam em `public/index.html`. O navegador envia o texto em blocos diretamente ao MyMemory. Se a resposta perder as quebras de linha, o cliente traduz cada linha daquele bloco separadamente.

O `server.js` serve os arquivos de `public/` e expõe uma rota independente para quem quiser consumir a tradução via HTTP.

```sh
curl -H "Content-Type: application/json" \
  -d '{"source":"en","target":"pt","text":"Good morning"}' \
  http://localhost:3000/api/translate
```

A rota reaproveita traduções em memória e aceita `MYMEMORY_EMAIL` como contato opcional. O cache e essa configuração só valem para chamadas à rota local.

[Limites de uso do MyMemory](https://mymemory.translated.net/doc/usagelimits.php)
