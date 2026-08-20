CodeFactory Task Manager — Manual do Projeto

Bem-vindo à documentação oficial do **CodeFactory Task Manager**. Este repositório contém uma aplicação web simples de gerenciamento de tarefas criada para demonstrar na prática os conceitos de **Versionamento com Git/GitHub**, **Containerização com Docker** e **Integração Contínua com GitHub Actions**.

---

**1. Sobre a Aplicação**

O **CodeFactory Task Manager** é uma aplicação *client-side* (executada diretamente no navegador) que permite ao usuário organizar suas demandas diárias.

Funcionalidades
-  Adicionar novas tarefas
-  Visualizar a lista de tarefas
-  Marcar tarefas como concluídas
-  Desfazer a conclusão de tarefas
-  Excluir tarefas
-  Persistência automática de dados no navegador (LocalStorage)

---

**2. Tecnologias Utilizadas**

- **Front-end:** HTML5, CSS3 e JavaScript (ES6)
- **Persistência:** LocalStorage API
- **Servidor Web / Container:** Nginx (imagem Alpine) e Docker
- **DevOps & CI/CD:** Git, GitHub (Branches, Pull Requests, Issues, Projects) e GitHub Actions

---

**3. Estrutura do Repositório**

```text
codefactory-task-manager/
├── .github/
│   └── workflows/
│       └── ci.yml             # Pipeline de Integração Contínua
├── index.html                 # Interface HTML
├── style.css                  # Estilização visual
├── script.js                  # Lógica e LocalStorage
├── Dockerfile                 # Configuração do container Nginx
├── .dockerignore              # Arquivos ignorados pelo Docker
├── .gitignore                 # Arquivos ignorados pelo Git
├── LICENSE                    # Licença MIT
└── README.md                  # Apresentação do projeto
```

**4. Como Executar a Aplicação**
Você pode executar este projeto de duas maneiras:

_Opção A: Diretamente no Navegador (Sem Docker)_
```text Clone o repositório:

Bash
git clone [https://github.com/SEU-USUARIO/codefactory-task-manager.git](https://github.com/SEU-USUARIO/codefactory-task-manager.git)
Acesse a pasta do projeto:

Bash
cd codefactory-task-manager
Abra o arquivo index.html em qualquer navegador web.
```

_Opção B: Utilizando Docker (Recomendado)_
```text Certifique-se de ter o Docker Desktop instalado e rodando na sua máquina.

Construa a imagem Docker:

Bash
docker build -t codefactory-task-manager .
Execute o container:

Bash
docker run -d --name codefactory-task-manager -p 8080:80 codefactory-task-manager
Acesse no seu navegador:

Plaintext
http://localhost:8080
```

**5. Fluxo de Trabalho e DevOps**
Modelo de Branches
main: Código estável em produção.

desenvolvimento: Branch principal de integração.

feature/*: Branches temporárias criadas para desenvolvimento de cada funcionalidade ou configuração.

Integração Contínua (CI)
Toda alteração enviada para as branches main ou desenvolvimento dispara automaticamente uma pipeline no GitHub Actions que valida:

A existência dos arquivos fundamentais do projeto.

A integridade e vinculo entre HTML, CSS e JS.

A sintaxe correta do código JavaScript (node --check).

6. Contribuidores
Trabalho desenvolvido colaborativamente por:

Integrante 1: Interface (HTML/CSS) e estrutura base (Andrey).

Integrante 2: Funcionalidades e LocalStorage (JS)(Kauã).

Integrante 3: Infraestrutura, Docker e GitHub Actions  (Christian).