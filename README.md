# Tracker Detector Extension (Firefox)

## Descrição
Extensão para Firefox que deteta trackers (third-party requests) durante a navegação. Monitoriza pedidos de rede, identifica domínios externos, compara com blocklists e apresenta os resultados numa interface interativa.

## Funcionalidades
- Deteção de pedidos third-party
- Identificação de trackers com blocklist
- Notificações em tempo real
- Armazenamento local (IndexedDB com Dexie.js)
- Interface organizada por site
- Avaliação de risco por TLD
- Exportação de dados em JSON
- Modo claro/escuro

## Tecnologias
- JavaScript (ES6)
- WebExtensions API (Firefox)
- IndexedDB (Dexie.js)
- HTML/CSS

## Estrutura
.    
├── manifest.json    
├── popup.html         
├── popup.js              
├── ui.html              
├── ui.js              
├── styles.css                  
├── js/                      
│   ├── background.js                    
│   ├── store.js                
│   ├── storeChild.js                                      
├── ext-libs/                   
│   └── dexie.js                      
├── icons/              
├── notrack_blocklist.json                  
├── untrusted_tlds.json                
├── package.json               
├── package-lock.json               
└── README.md      

## Instalação
1. Fazer download do projeto (.zip) e extrair
2. Abrir Firefox
3. Ir para:
about:debugging#/runtime/this-firefox
4. Clicar em "Load Temporary Add-on"
5. Selecionar o ficheiro:
manifest.json

## Como executar e testar
1. Clicar no ícone da extensão
2. A interface (ui.html) abre
3. Navegar em diferentes sites
4. A extensão começa automaticamente a capturar requests

## Testes
- Expandir sites para ver trackers
- Ver notificações de trackers conhecidos
- Botão "Clear" limpa dados
- Botão "Download" exporta JSON
- Alternar tema com botão

## Atualizar código
Após alterações:
1. Voltar a:
about:debugging#/runtime/this-firefox
2. Clicar em:
Reload

## Funcionamento
- Intercepta pedidos via webRequest
- Distingue first-party vs third-party
- Compara com blocklist
- Guarda dados no IndexedDB
- Interface apresenta relações site → trackers

## Notas técnicas
- Usa Manifest V2 (browser.browserAction)
- Dexie.js simplifica IndexedDB
- Comunicação UI ↔ background via runtime.sendMessage
- Processamento assíncrono de eventos

## Limitações
- Não bloqueia trackers (apenas deteta)
- Dependente de listas estáticas
- Classificação pode não ser perfeita

## Melhorias futuras
- Bloqueio automático
- Melhor classificação
- Dashboard com estatísticas
- Suporte multi-browser

## Conclusão
Ferramenta para análise de tracking e privacidade durante navegação web, útil para estudo e compreensão do comportamento de trackers.
