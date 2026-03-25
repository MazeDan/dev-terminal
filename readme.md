# Dev Terminal Setup

Configuração do meu ambiente de desenvolvimento para projetos **Laravel + Docker + WSL**.

Este repositório contém meu `.bashrc` com comandos personalizados para acelerar o desenvolvimento com Laravel.

---

# 🚀 Tecnologias utilizadas

* Laravel
* Docker
* Laravel Sail
* WSL
* VS Code

---

# ⚙️ Comandos disponíveis

## Criar projeto Laravel

```bash
laravel nome-do-projeto
```

Cria automaticamente um projeto Laravel com Docker (Sail), executa as migrations e abre o projeto no VS Code.

Exemplo:

```bash
laravel todo-list
```

---

## Subir containers

```bash
dev
```

Inicia os containers Docker do projeto.

---

## Parar containers

```bash
stop
```

Para os containers Docker.

---

## Rodar comandos Artisan

```bash
art comando
```

Exemplos:

```bash
art migrate
art route:list
art make:model Task -m
```

---

## Resetar banco de dados

```bash
fresh
```

Apaga o banco de dados e roda todas as migrations novamente.

---

## Ajuda

```bash
help-dev
```

Mostra todos os comandos disponíveis no terminal.

---

# 💻 Instalação em um novo computador

Clone o repositório:

```bash
git clone https://github.com/mazedan/dev-terminal.git
```

Entre na pasta:

```bash
cd dev-terminal
```

Copie o `.bashrc`:

```bash
cp .bashrc ~/
```

Atualize o terminal:

```bash
source ~/.bashrc
```

Pronto. Seu ambiente de desenvolvimento estará configurado.

---

# 📌 Observação

Este setup foi criado para ser usado com:

* WSL no Windows
* Docker Desktop
* VS Code

---

# 👨‍💻 Autor

Daniel Santana Bispo
Estudante de Ciência da Computação
