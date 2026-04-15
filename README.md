# 🚀 GitLab Lab DevOps

Projeto desenvolvido com foco em práticas modernas de desenvolvimento e DevOps, utilizando CI/CD, Docker e Terraform.

---

## 📌 Sobre o Projeto
Este projeto tem como objetivo demonstrar na prática a construção de um fluxo completo de desenvolvimento moderno, incluindo:

- Versionamento com Git
- Integração contínua (CI)
- Pipeline automatizado no GitLab
- Containerização com Docker
- Infraestrutura como Código com Terraform

---

## 🛠️ Tecnologias Utilizadas

### 💻 Aplicação
- Node.js
- JavaScript

### ⚙️ DevOps e CI/CD
- GitLab CI/CD
- Docker
- Terraform

### 🧰 Ferramentas
- Git
- GitHub
- GitLab

### 🖥️ Ambiente
- Linux (CLI)
- Cloud Shell

---

## 📁 Estrutura do Projeto

```bash
gitlab-lab-devops/
├── app/
│   ├── index.js
│   ├── test.js
│   ├── package.json
│   └── Dockerfile
├── docs/
├── infra/
│   ├── provider.tf
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
├── .gitlab-ci.yml
├── README.md
└── .gitignore
🚀 Pipeline CI/CD

O projeto utiliza GitLab CI/CD com os seguintes estágios:

🧪 Test
Execução de testes automatizados com Node.js
🔨 Build
Validação da aplicação
🐳 Docker
Build da imagem da aplicação
🏗️ Terraform
Inicialização e validação da infraestrutura
🐳 Docker
Build da imagem
docker build -t joaobreno5/gitlab-lab-devops:latest ./app
Executar container
docker run --rm joaobreno5/gitlab-lab-devops:latest
🏗️ Infraestrutura como Código (Terraform)

O projeto utiliza Terraform para demonstrar conceitos básicos de IaC.

Comandos utilizados:
cd infra
terraform init
terraform validate
terraform plan
🧠 Conceitos Aplicados
Git Flow (branch, commit, merge request)
Integração contínua (CI)
Pipeline multi-stage
Containerização
Infraestrutura como Código (IaC)
Automação de processos
📊 Resultados
Pipeline CI/CD funcional ✔️
Testes automatizados ✔️
Build Docker ✔️
Terraform integrado ✔️
Fluxo profissional de desenvolvimento ✔️
🔗 Links
GitLab: https://gitlab.com/joaobreno4/gitlab-lab-devops
Docker Hub: https://hub.docker.com/
GitHub: (adicione quando subir)
🔮 Melhorias Futuras
Deploy automático em nuvem
Integração com Cloud Build (GCP)
Publicação automática de imagem Docker
Pipeline com lint e segurança
👨‍💻 Autor

João Breno da Silva

📄 Licença

Este projeto está sob a licença MIT.


---

# ✅ 2. Salvar

- `CTRL + O` → Enter  
- `CTRL + X`

---

# ✅ 3. Commitar

```bash
git add README.md
git commit -m "docs: readme final nivel devops profissional"
git push
