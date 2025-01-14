API:
* Documentação da API do WebODM
* Documentação da API do AgroSmart (linkar com ele)
* Diagramas de fluxo com NodeODM e o AgroSmartAPI
* Padrão de API do WebODM para comunicar com o AgroSmart
  * Como checar se uma task ou projeto é valido e se aquele usuario tem permissão de acessa-la.
***

# 🌐 Geral  

## 🛠️ Configuração do Arquivo `.env` 

O arquivo `.env` é utilizado para gerenciar variáveis de ambiente no projeto. Ele permite centralizar configurações importantes em um único lugar, tornando o código mais limpo, seguro e fácil de configurar. Em vez de hardcodear informações sensíveis, como caminhos, senhas ou URLs, você as define no `.env` e as utiliza no código de maneira dinâmica.

### ❓ Por que usar o `.env`?  
- **Segurança**: Evita expor informações sensíveis no código-fonte.
- **Facilidade de Configuração**: Permite alterar configurações sem modificar o código diretamente.
- **Flexibilidade**: Facilita o uso de diferentes configurações para ambientes como desenvolvimento, teste e produção.

### 📋 O que deve ser configurado no `.env`?
O arquivo `.env` contém as seguintes variáveis e suas funções:

```env
WO_HOST=localhost                   # Host do servidor web
WO_PORT=8000                        # Porta onde o servidor será executado
WO_MEDIA_DIR=D:/drives/webodm/media # Diretório onde arquivos de mídia serão armazenados
WO_DB_DIR=D:/drives/webodm/db       # Diretório onde o banco de dados será armazenado
WO_SSL=NO                           # Indica se o SSL está habilitado (YES/NO)
WO_SSL_KEY=                         # Caminho para o arquivo de chave SSL (se WO_SSL=YES)
WO_SSL_CERT=                        # Caminho para o arquivo de certificado SSL (se WO_SSL=YES)
WO_SSL_INSECURE_PORT_REDIRECT=80    # Porta de redirecionamento para conexões inseguras
WO_DEBUG=NO                         # Habilita ou desabilita o modo debug (YES/NO)
WO_DEV=NO                           # Habilita ou desabilita o modo de desenvolvimento (YES/NO)
WO_BROKER=redis://broker            # Endereço do broker para comunicação interna
WO_DEFAULT_NODES=1                  # Número padrão de nós a serem usados
WO_SETTINGS=                        # Configurações adicionais específicas do projeto
WO_AGROSMART_API_ADDRESS=           # Endereço da API AgroSmart (se aplicável)
WO_DISABLE_PERMISSIONS=NO           # Desativa as permissões (YES/NO)
NODEODM_DIR=D:/projects/NodeODM     # Diretório do NodeODM
```

### ⚡ Configurações Essenciais do .env para o Funcionamento

1. **WO_MEDIA_DIR**  
   Este diretório deve ser criado no seu dispositivo local e será utilizado para armazenar todas as mídias geradas durante o processamento, como ortomosaicos, detecções de IA, entre outros.  
   Certifique-se de que o caminho configurado (`D:/drives/webodm/media`) existe no seu ambiente para evitar erros durante o uso do projeto.

2. **WO_DB_DIR**  
   Esse caminho indica onde o banco de dados será armazenado.  
   O banco de dados é crucial para armazenar dados gerados pelo sistema, como informações de usuário, histórico de processos e outros dados.  
   Certifique-se de criar o diretório (`D:/drives/webodm/db`) antes de iniciar o projeto para evitar falhas de inicialização.

3. **WO_AGROSMART_API_ADDRESS**  
   Esta variável define o endereço para comunicação com a API AgroSmart, que é usada como parte das funcionalidades do backend do projeto para o processamento das inteligências artificiais, conforme documentado na API AgroSmart.  
   O exemplo de configuração seria algo como:
   `WO_AGROSMART_API_ADDRESS=http://<seu_endereço_de_ip>:<porta_agrosmartAPI>`

4. **NODEODM_DIR**  
   O NodeODM é utilizado no projeto para a criação e processamento de modelos geoespaciais.  
   O caminho configurado nesta variável (`D:/projects/NodeODM`) deve apontar para o diretório onde o NodeODM está armazenado.  
   Garanta que este diretório está corretamente configurado para evitar problemas ao executar funções relacionadas ao NodeODM.




## Bibliotecas do Projeto: 
Leaflet, Leaflet-Draw, ... e versões, link do bootstrap
