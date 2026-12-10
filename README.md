<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./.github/formacao-laravel-banner-dark.png">
    <img src="./.github/formacao-laravel-banner.png" alt="Formação Laravel: dos fundamentos ao avançado, estudos e exercícios práticos sem uso de IA">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/carlos0ff/formacao-laravel/stargazers"><img src="https://img.shields.io/github/stars/carlos0ff/formacao-laravel?labelColor=1f2328&style=for-the-badge&color=e3b341&label=STARS&logo=github" alt="Stars"></a>
  <a href="https://github.com/carlos0ff/formacao-laravel/network/members"><img src="https://img.shields.io/github/forks/carlos0ff/formacao-laravel?labelColor=1f2328&style=for-the-badge&color=2f81f7&label=FORKS&logo=git" alt="Forks"></a>
  <a href="https://github.com/carlos0ff/formacao-laravel/issues"><img src="https://img.shields.io/github/issues/carlos0ff/formacao-laravel?labelColor=1f2328&style=for-the-badge&color=3fb950&label=ISSUES&logo=github" alt="Issues"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/static/v1?label=LICENSE&message=MIT&color=f0883e&labelColor=1f2328&style=for-the-badge&logo=opensourceinitiative" alt="Licença: MIT"></a>
  <img src="https://img.shields.io/static/v1?label=Laravel&message=13&color=FF2D20&labelColor=1f2328&style=for-the-badge&logo=laravel" alt="Laravel 13">
  <img src="https://img.shields.io/static/v1?label=Linguagem&message=PHP&color=777BB4&labelColor=1f2328&style=for-the-badge&logo=php" alt="Linguagem: PHP">
</p>

# Formação Laravel

Repositório dedicado aos estudos de **Laravel**, desde os fundamentos do framework até conceitos avançados, com exemplos práticos e exercícios desenvolvidos durante o aprendizado, sem uso de IA.

## 🎯 O que será estudado

- Rotas, controllers e middlewares
- Views com Blade e componentes
- Banco de dados com migrations, seeders e factories
- Eloquent ORM e relacionamentos
- Validação de formulários e Form Requests
- Autenticação e autorização
- Filas, eventos e jobs
- APIs REST com Laravel
- Testes com PHPUnit
- Front-end com Vite

## 🧰 Tecnologias

| Tecnologia | Uso |
|---|---|
| PHP 8.3+ | Linguagem |
| Laravel 13 | Framework |
| SQLite | Banco de dados local |
| Blade | Views |
| Vite | Build do front-end |
| PHPUnit | Testes |
| Laravel Pint | Padrão de código |

## ⚙️ Como rodar

Pré-requisitos: **PHP 8.3+**, **Composer** e **Node.js**.

```bash
git clone https://github.com/carlos0ff/formacao-laravel.git
cd formacao-laravel

composer setup
composer dev
```

O `composer setup` instala as dependências, cria o `.env`, gera a chave e roda as migrations. O `composer dev` sobe o servidor, a fila, os logs e o Vite juntos.

A aplicação fica em `http://localhost:8000`.

## 🧪 Testes

```bash
php artisan test
```

## Autor 👨‍💻

| [<img src="https://avatars.githubusercontent.com/u/49466705?s=115" width="115" /><br /><sub>@carlos0ff</sub>](https://github.com/carlos0ff) |
|:-:|

## Licença

Distribuído sob a licença [MIT](./LICENSE).
