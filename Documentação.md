# 📚 API  

## 🔗 Documentação da API do WebODM  

### 📥 Download dos Ortomosaicos  

O download dos ortomosaicos é feito através da classe `TaskDownloads`.  

- **Localização**:
  - Linha: 360  
  - Arquivo: [tasks.py](https://github.com/LSIIM/WebODM/blob/master/app/api/tasks.py "tasks.py")  

Ele também pode ser feito por outra classe que ainda não foi identificada, mas é referenciada no comentário. O download é iniciado pegando a stream do node e depois baixando o arquivo pela stream.

### 🌐 API de acesso aos tiles usados para criação do mapa  

- **X, Y**: posições calculadas a partir da latitude e longitude.  
  - Ler: [Calcular X e Y](https://stackoverflow.com/questions/21513646/how-to-get-x-y-z-coordinates-of-tile-by-click-on-leaflet-map "Calcular X e Y")  
- **Z**: zoom.  

- **Localização**:
- Linha: 39-44  
  - Arquivo: [url.py](https://github.com/LSIIM/WebODM/blob/master/app/api/urls.py "url.py")  

Essa API é usada no front-end com uma biblioteca chamada `Leaflet`, que é utilizada para desenhar o mapa. Para mais informações, consulte: [Leaflet](https://leafletjs.com/reference.html "Leaflet").

### 📡 API para salvar `field_detection.geojson` para processamentos AI  

- **Endpoint**: `http://<webapp_ip>:<webapp_port>/api/projects/<project_id>/tasks/<task_id>/save/field`  
- **Método**: `POST ` 
- **Headers**:  
  - `Content-Type: application/json`  

- **Descrição**:  
  Esta API permite salvar dados geoespaciais no formato GeoJSON, utilizado nos processamentos AI. O que estiver dentro do `payload` será salvo em `/media/project/<project_id>/task/<task_id>/assets/ai_detections/fields/field_detection.geojson`.  

- **Body Schema**:  
  ```json
  {
    "payload": {
      "field_detection.geojson"
    },
    "required": ["payload"]
  }

### 🐄 Detecção de Gado  

- **Endpoint**: `http://<webapp_ip>:<webapp_port>/api/projects/<project_id>/tasks/<task_id>/ai/detections/cattle`  
- **Método**: `GET`  
- **Descrição**: Retorna um JSON contendo o conteúdo do arquivo GeoJSON de detecção de gado, se disponível. Este arquivo inclui as áreas identificadas com presença de gado na área especificada da tarefa.  

### 🌾 Detecção de Culturas (Soja ou Milho)

- **Endpoint**: `http://<webapp_ip>:<webapp_port>/api/projects/<project_id>/tasks/<task_id>/ai/detections/<detection_type>`  
  - **Substitua `<detection_type>`** por `soy` para detecções de soja ou `corn` para detecções de milho.
- **Método**: `GET`  
- **Descrição**:  Retorna uma lista de objetos, cada um contendo o conteúdo de um arquivo GeoJSON para a detecção do tipo de cultura especificado (`soy` ou `corn`). Cada objeto representa um talhão diferente na área da tarefa especificada e possuem os atributos:
  - `field_number`: que referencia o ID do talhão,  
  - `content`: que contém os dados do arquivo GeoJSON.  

### 📏 Detecção de Polígonos de Campos

- **Endpoint**: `http://<webapp_ip>:<webapp_port>/api/projects/<project_id>/tasks/<task_id>/ai/detections/field`  
- **Método**: `GET`  
- **Descrição**: Retorna um JSON com o conteúdo do arquivo GeoJSON que mapeia os polígonos dos talhões dentro da área da tarefa especificada.  



### 🗺️ API para iniciar processamento dos ortomosaicos

Substitua `<webapp_ip>` e `<webapp_port>` pelos valores corretos do seu ambiente para acessar os endpoints. Em ambiente de desenvolvimento é `http://localhost:8000`

- **Endpoint:** `http://<webapp_ip>:<webapp_port>/api/projects/<project_id>/tasks/<task_id>/process`
- **Método:** POST
- **Query Parameters:**
  - `project_pk` (integer, required): ID do projeto.
  - `pk` (string, required): ID da tarefa.
- **Headers:**
  - `Content-Type: application/json`
- **Descrição:** Envia um `payload` para um endpoint especificado pela variável de ambiente `WO_AGROSMART_API_ADDRESS`. O `type` e `subtype` identificam qual subrota será chamada. 

- **Body Schema:**
  ```json
  {
    "type": {
      "type": "string"
    },
    "payload": {
      "type": "object"
    },
    "required": ["type", "payload"]
  }

- #### Tipo: cattle

  - **Body Schema:**
  ```json
  {
    "type": "cattle",
    "payload": {
      "processing_requests": {
        "identification": { "type": "boolean" },
        "weight": { "type": "boolean" }
      },
      "required": ["identification", "weight"]
    },
    "required": ["type", "payload"]
  }
  ```


  - **Example Body:**
  ```json
  {
    "type": "cattle",
    "payload": {
      "processing_requests": {
        "identification": true,
        "weight": true
      }
    }
  }
 

- #### Tipo: polynomial-health

  - **Body Schema:**
  ```json
  {
    "type": "polynomial-health",
    "payload": {
        "processing_requests": {
          "fields_to_process": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "field_id": { "type": "number" },
                "polynomial_degree": {
                  "type": "number"
                },
                "points": {
                  "type": "array",
                  "items": {
                    "type": "object",
                    "properties": {
                      "x": { "type": "number" },
                      "y": { "type": "number" }
                    },
                    "required": ["x", "y"]
                  }
                }
              },
              "required": [
                "field_id",
                "polynomial_degree",
                "points"
              ]
            }
        }
      },
      "required": ["fields_to_process"]
    },
    "required": ["type", "payload"]
  }
  ```

  - **Example Body:**
  ```json
  {
    "type": "polynomial-health",
    "payload": {
      "processing_requests": {
        "fields_to_process": [
          {
            "field_id": 0,
            "polynomial_degree": 2,
            "points": [
              { "x": 0, "y": 0 },
              { "x": 1, "y": 1 }
            ]
          }
        ]
      }
    }
  }
  ```

- #### Tipo: weeds

  O weed_type podem ser ("soy", "corn", "cane").

   - **Body Schema:**
  ```json
  {
    "type": "{weed_type}",
    "payload": {
      "processing_requests": {
        "fields_to_process": {
         "type": "array",
         "items": { "type": "number" }
       }
      },
      "required": ["fields_to_process"]
    },
    "required": ["type", "payload"]
  }
  ```

   - **Example Body:**
  ```json
  {
    "type": "soy",
    "payload": {
        "processing_requests": {
        "fields_to_process": [3, 4, 5]
      }
    }
  }
  ```

   - **Example Body:**
  ```json
  {
    "type": "corn",
    "payload": {
        "processing_requests": {
        "fields_to_process": [3, 4, 5]
      }
    }
  }
  ```

   - **Example Body:**
  ```json
  {
    "type": "cane",
    "payload": {
        "processing_requests": {
        "fields_to_process": [3, 4, 5]
      }
    }
  }
  ```

### 🌱 API Spray Lines

- **Endpoint:**`http://<webapp_ip>:<webapp_port>/api/projects/<project_id>/tasks/<task_id>/process/spraylines`
- **Método:** `POST`
- **Query Parameters:**
  - `project_pk` (integer, required): ID do projeto.
  - `pk` (string, required): ID da tarefa.
- **Headers:**
  - `Content-Type: application/json`
- **Descrição:** Envia um `processing_requests` para um endpoint especificado pela variavel de ambiente `WO_AGROSMART_API_ADDRESS`.

  - **Body Schema:**
  ```json
  "processing_requests": {
    "type": "object",
    "properties": {
      "distancia": { "type": "number" },
      "angulo": { "type": "number" },
      "fields_to_process": {
        "type": "array",
        "items": { "type": "number" }
      },
    },
    "required": ["distancia", "angulo", "fields_to_process"]
  }
  ```

  - **Example Body:**
  ```json
  {
   "processing_requests": {
     "distancia":10,
     "angulo":45,
     "fields_to_process":[1, 3]
   }
  }
  ```

### 🚁 API Export Spray Lines 

- **Endpoint:** `http://<webapp_ip>:<webapp_port>/api/projects/<project_id>/tasks/<task_id>/export/spraylines`
- **Método:** POST
- **Query Parameters:**
  - `project_pk` (integer, required): ID do projeto.
  - `pk` (string, required): ID da tarefa.
- **Headers:**
  - `Content-Type: application/json`
- **Descrição:** Envia um `processing_requests` para um endpoint especificado pela variável de ambiente `WO_AGROSMART_API_ADDRESS`.

  - **Body Schema:**
  ```json
  {
    "type": "object",
    "properties": {
        "field_id": { "type": "number" },
        "export_format": { "type": "string" }
    },
    "required": ["field_id", "export_format"]
  }
  ```

  - **Example Body:**
  ```json
  {
    "processing_requests": {
      "field_id": 1,
  	  "export_format": "xml"
    }
  }
  ```

### 📊 API Polinomial Health

- **Endpoint:**`http://<webapp_ip>:<webapp_port>/api/projects/<project_id>/tasks/<task_id>/process/polinomialHealth`
- **Método:** POST
- **Query Parameters:**
  - `project_pk` (integer, required): ID do projeto.
  - `pk` (string, required): ID da tarefa.
- **Headers:**
  - `Content-Type: application/json`
- **Descrição:** Envia um `processing_requests` para um endpoint especificado pela variavel de ambiente `WO_AGROSMART_API_ADDRESS`.

- **Body Schema:**

```json
  {
    "type": "object",
    "properties": {
      "processing_requests": {
        "type": "object",
        "properties": {
          "fields_to_process": {
            "type": "array",
            "items": { "type": "number" }
          },
          "polynomial_degree": {
            "type": "number"
          },
          "points": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "x": { "type": "number" },
                "y": { "type": "number" }
              },
              "required": ["x", "y"]
            }
          }
        },
        "required": ["fields_to_process", "polynomial_degree", "points"]
      }
    },
    "required": ["processing_requests"]
  }
```

- **Example Body:**

```json
  {
    "processing_requests": {
      "fields_to_process": [1, 2],
      "polynomial_degree": 3, 
      "points": [],
    },
  }
```


### 🌍 Exibição do Mapa 

  Ele é dividido em dois componentes, o primeiro componente, a `MapView`, é responsável por exibir algumas informações adicionais além do mapa. Onde a magia realmente acontece é no componente chamado `Map`.

- **`MapView`** Localização:
  - Linha: 8
  - Arquivo: [MapView.jsx](https://github.com/LSIIM/WebODM/blob/master/app/static/app/js/MapView.jsx "MapView.jsx")
  - Nota: A funcionalidade de renderização está na função `render`, como é o padrão de componentes do React.

- **`Map`** Localização:
  - Linha: 33
  - Arquivo: [Map.jsx](https://github.com/LSIIM/WebODM/blob/master/app/static/app/js/components/Map.jsx "Map.jsx")
  - Nota: A função mais importante é a `loadImageryLayers` porque ela é responsável por passar a API dos tiles do back-end para o Leaflet, que irá renderizar a imagem. Ali é possível incluir código para criar novos popups, desenhar polígonos e adicionar os próprios tiles, desde que seja seguido o padrão do Leaflet e passado uma API adequada. Leia mais sobre Leaflet: [Leaflet](https://leafletjs.com/reference.html "Leaflet"). _É ali que seria possível implementar o desenho das detecções de objeto e da divisão de talhões._



### 🎛️ Botões de IA

Os botões de IA que ficam na parte superior do mapa são controlados em um único lugar: [MapView.jsx](https://github.com/LSIIM/WebODM/blob/master/app/static/app/js/MapView.jsx "MapView.jsx"). O código de controle das rotas de acesso e labels estão todas a seguir:
  ```javascript
    // label: what's written on the button
    // type: corresponds to the internal representation of that type.
    // name: the trailing name for the route.
    // icon: the icon.
    let aiTypes = [
      {
        label: _("IA Gado"),
        type: "ai_cattle",
        name: "cattle", //route
        icon: "glyphicon glyphicon-screenshot",
      },
      {
        label: _("IA Talhão"),
        type: "ai_field",
        name: "field", //route
        icon: "glyphicon glyphicon-screenshot",
      },
      {
        label: _("IA Daninha (soja)"),
        type: "ai_soy",
        name: "soy", //route
        icon: "glyphicon glyphicon-screenshot",
      },
      {
        label: _("IA Daninha (milho)"),
        type: "ai_corn",
        name: "corn", //route
        icon: "glyphicon glyphicon-screenshot",
      },
      {
        label: _("IA Daninha (cana)"),
        type: "ai_cane",
        name: "cane", // route
        icon: "glyphicon glyphicon-screenshot",
      },
    ]
```

Apenas adicionar um novo tipo não fará com que um novo botão apareça apesar de fazer uma nova checkbox aparecer. Para adicionar um novo botão é preciso adicionar um novo caminho de asset e adicionar seus respectivos tipos em outros lugares.
- No [Task.py](https://github.com/LSIIM/WebODM/blob/dev/app/models/task.py "Task.py"): Adicione um novo caminho de um asset em `ASSETS_MAP` e adicione um tipo a `types` em `get_map_items`. Exemplo: 

```python
ASSETS_MAP = {
	'cattle_detection.geojson': os.path.join('ai_detections','cattle', 'cattle_detection.geojson')
}
class Task (models.Models):

    def get_map_items(self):
		types = []
		
		if 'cattle_detection.geojson' in self.available_assets: types.append('ai_cattle')
```
- No [Map.jsx](https://github.com/LSIIM/WebODM/blob/master/app/static/app/js/components/Map.jsx "Map.jsx"): Adicione o novo tipo a `let availableAISelections = ['ai_cattle', 'ai_corn', 'ai_field', 'ai_soy', 'ai_cane]`

  











## 🔗 Documentação da AgroSmart API

A **Agrosmart API** é uma interface desenvolvida para trabalhar em conjunto com o **WebODM Agrosmart**, oferecendo funcionalidades avançadas para gerenciar e processar tarefas relacionadas à Inteligência Artificial no contexto de agricultura de precisão. Ela facilita operações como análise da saúde de campos, processamento de imagens, entre outras. A API é essencial para integrar e automatizar fluxos de trabalho inteligentes no ambiente do WebODM Agrosmart.

📄 Para mais detalhes sobre os endpoints e sua utilização, consulte a [documentação oficial da Agrosmart API](https://github.com/LSIIM/AgroSmart-AI_api/blob/master/README.md).



## 🔗 Diagramas de fluxo com NodeODM e o AgroSmartAPI
## 🔗 Padrão de API do WebODM para comunicar com o AgroSmart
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
