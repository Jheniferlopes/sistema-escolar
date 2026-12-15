# Cardápio Iracema — Sistema de Gestão da Alimentação Escolar

Versão com identidade visual azul e branca, painel administrativo e portal dos estudantes.

## Executar
1. Instale Python 3.10+.
2. Extraia o ZIP e abra a pasta no VS Code.
3. No terminal, execute `pip install -r requirements.txt`.
4. Execute `python app.py`.
5. Acesse `http://127.0.0.1:5000`.

Primeiro acesso administrativo:
- login: `admin`
- senha: `Merenda@123`

Cadastre usuários em **Usuários e alunos**. Para cadastrar um estudante, selecione o perfil **Aluno**, informe matrícula e turma e crie login e senha. O aluno acessa o mesmo endereço e, após entrar, verá somente o cardápio da semana atual.

## Cardápio semanal
A equipe autorizada cadastra uma linha por refeição e data em **Cardápio**. O portal do aluno filtra automaticamente os registros de segunda a domingo da semana atual. Assim, os estudantes conseguem consultar o planejamento semanal, mas não veem estoque nem informações administrativas.

## Banco de dados
SQLite cria `merenda.db` automaticamente na primeira execução. A tabela `usuarios` armazena também matrícula e turma; usuários com perfil `Aluno` representam os estudantes. Cardápios, alimentos, fornecedores, movimentações e consumo ficam em tabelas próprias. O app adiciona as colunas de matrícula/turma em um banco anterior, quando necessário.

## Observações importantes
- Troque a senha inicial e configure uma `SECRET_KEY` própria antes de qualquer implantação.
- Esta é uma versão acadêmica para demonstração local, não uma implantação pronta para uso institucional.
- Para disponibilizar aos alunos em diferentes celulares/computadores, será necessário hospedar o sistema em um servidor com HTTPS e configurar backup e segurança.
- Os alunos precisam receber credenciais individuais. Não publique uma conta compartilhada.

## Publicar no Render (com banco SQLite persistente)
Este pacote está preparado para iniciar com Gunicorn e usar o caminho `DATABASE_PATH`.
No Render, crie um Web Service ligado ao repositório GitHub e configure:
- Root Directory: `sistema_merenda_escolar`
- Build Command: `pip install -r requirements.txt`
- Start Command: `gunicorn app:app`
- Environment Variable: `DATABASE_PATH=/var/data/merenda.db`
- Environment Variable: `SECRET_KEY` com uma chave aleatória longa e privada
- Adicione um Persistent Disk no serviço, Mount Path `/var/data` (recurso pago).
Não use este SQLite em plano gratuito/sem disco persistente: os dados podem ser apagados em reinicializações ou novas implantações. Esta configuração é adequada apenas para uma instalação pequena de instância única; para maior escala, migre para PostgreSQL.
