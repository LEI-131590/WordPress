# WordPress

Projeto desenvolvido no âmbito da Ficha Laboratorial nº 6.

## Acesso ao WordPress

- Endereço: http://localhost
- Painel de administração: http://localhost/wp-admin/
- Utilizador: admincata
- Palavra-passe: definida durante a instalação (não publicada por segurança).

## PhpMyAdmin

- Endereço: http://localhost:8081/

## Estrutura do projeto

- `docker-compose.yml`: configuração dos contentores Docker.
- `db/backup.sql`: cópia de segurança da base de dados.
- `wp-content/`: conteúdos do WordPress.
- `.gitignore`: impede a publicação do ficheiro `.env`.