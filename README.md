<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./.github/laravel-developer-dark.svg?v=d5597963ef">
    <img src="./.github/laravel-developer-light.svg?v=d5597963ef" width="640" alt="Laravel Developer — Das primeiras rotas em Laravel às APIs com testes automatizados">
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel">
  <a href="https://github.com/carlos0ff/formacao-laravel/stargazers"><img src="https://img.shields.io/github/stars/carlos0ff/formacao-laravel?labelColor=1f2328&style=for-the-badge&color=e3b341&label=STARS&logo=github" alt="Stars"></a>
  <img src="https://img.shields.io/badge/Blade-B62920?style=for-the-badge&logo=laravel&logoColor=white" alt="Blade">
  <a href="https://github.com/carlos0ff/formacao-laravel/network/members"><img src="https://img.shields.io/github/forks/carlos0ff/formacao-laravel?labelColor=1f2328&style=for-the-badge&color=2f81f7&label=FORKS&logo=git" alt="Forks"></a>
  <img src="https://img.shields.io/badge/SQLite-13547A?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite">
  <a href="https://github.com/carlos0ff/formacao-laravel/issues"><img src="https://img.shields.io/github/issues/carlos0ff/formacao-laravel?labelColor=1f2328&style=for-the-badge&color=3fb950&label=ISSUES&logo=github" alt="Issues"></a>
  <img src="https://img.shields.io/badge/Vite-6156CF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-f0883e?style=for-the-badge&labelColor=1f2328&logo=opensourceinitiative&logoColor=42b66b" alt="Licença MIT"></a>
  <img src="https://img.shields.io/badge/PHPUnit-3555A2?style=for-the-badge&logo=php&logoColor=white" alt="PHPUnit">
</p>

# Formação Laravel

O **Formação Laravel** reúne meus estudos do framework, das primeiras rotas às APIs e aos testes automatizados. Desenvolvo os exercícios para praticar cada etapa da implementação.

> **Uso de IA** — Desenvolvo o código do projeto sem IA. Usei IA para criar as imagens e editar este README.

## Trilha de estudos

| Etapa | Conteúdo planejado | Exercício sugerido |
| --- | --- | --- |
| 01 · Requisições | Rotas, controllers e middlewares | Seguir uma requisição até a resposta |
| 02 · Interface | Blade, componentes e Vite | Reutilizar um formulário em duas páginas |
| 03 · Persistência | SQLite, migrações, seeders, factories e Eloquent | Relacionar duas tabelas e consultar seus registros |
| 04 · Validação | Form Requests, autenticação e autorização | Restringir a edição ao autor do registro |
| 05 · Processamento | Eventos, filas e jobs | Processar uma notificação em segundo plano |
| 06 · API e testes | API REST e PHPUnit | Testar uma resposta válida e um erro de validação |

## Execução local

Para uma instalação nova, use PHP 8.4.1 ou superior com PDO SQLite, Composer, Node.js 22.12 ou superior e npm.

```bash
git clone https://github.com/carlos0ff/formacao-laravel.git
cd formacao-laravel
composer setup
composer dev
```

O script `setup` instala as dependências, prepara o arquivo `.env`, gera a chave da aplicação, executa as migrações e compila o frontend. Para voltar ao projeto depois, execute apenas `composer dev` e abra [localhost:8000](http://localhost:8000).

Para o primeiro exercício, siga a rota `/` em [routes/web.php](./routes/web.php) até a view `welcome`. Altere um texto na página e confira o resultado no navegador.

## Testes

Em outro terminal, na raiz do repositório, execute os testes e confira o estilo do código com o Laravel Pint.

```bash
php artisan test
./vendor/bin/pint --test
```

## Autor

| [<img src="https://avatars.githubusercontent.com/u/49466705?s=115" width="115" /><br /><sub>@carlos0ff</sub>](https://github.com/carlos0ff) |
|:-:|

## Licença

Distribuído sob a licença [MIT](./LICENSE).
