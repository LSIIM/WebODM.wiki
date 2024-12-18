# 🛠️ Requerimentos
* [Git](https://git-scm.com/downloads)
* [Docker](https://www.docker.com/get-started/)
* Windows: Git-Bash ou WSL.

**Nota para Windows**: Git-Bash e WSL **são** opcionais para rodar o projeto, mas **devem** estar presentes para desenvolvimento! A partir daqui, sempre que referenciarmos _terminal_ estamos nos referindo a eles. 🚀

# 🧰 Instalação
Abra seu terminal e rode os seguintes códigos:
```bash
git clone https://github.com/LSIIM/WebODM --config core.autocrlf=input
cd WebODM
docker build -f "./Dockerfile_Base" -t webodm_webapp_base:latest .
docker build -t webodm_webapp:latest .
```

# 🎬 Execução
Depois de instalado, para executar o WebODM, rode um dos seguintes códigos no seu terminal:
- *Produção*: `docker compose up`
- *Desenvolvimento*: `./webodm.sh start --dev`

![Ok](https://github.com/user-attachments/assets/767d1fd8-6d99-4956-8889-e23d84bcc6d1)
