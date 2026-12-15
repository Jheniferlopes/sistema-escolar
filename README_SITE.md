# Cardápio Iracema — projeto web

Sistema web responsivo para computador, tablet e celular. A interface usa HTML5, CSS3 e JavaScript; o servidor usa Python/Flask e SQLite.

## Perfis e permissões
- **Administrador:** cadastra e exclui todos os perfis. Não pode excluir a própria conta pela sessão atual nem o último administrador.
- **Secretaria:** cadastra, consulta e exclui somente usuários da Cozinha e Alunos. Não vê nem consegue administrar contas de Administrador ou Secretaria.
- **Cozinheira:** acessa as funções operacionais autorizadas, sem gerenciamento de usuários.
- **Aluno:** consulta o cardápio da semana (café da manhã, almoço e café da tarde).

As permissões são verificadas no servidor, não apenas escondidas na interface. Senhas são armazenadas com hash.

## Abrir no VS Code (Windows)
1. Extraia o ZIP.
2. No VS Code, use **Arquivo → Abrir Pasta** e escolha a pasta `cardapio_iracema`.
3. Abra **Terminal → Novo Terminal**.
4. Execute:

```bash
python -m venv .venv
```

Ative o ambiente:
- Windows PowerShell: `.venv\\Scripts\\Activate.ps1`
- macOS/Linux: `source .venv/bin/activate`

Instale e inicie:

```bash
pip install -r requirements.txt
python app.py
```

Acesse `http://127.0.0.1:5000` no navegador do computador.

## Primeiro acesso
Em um banco novo, o sistema cria o usuário `admin` com senha inicial `Merenda@123`. Troque essa senha assim que entrar e antes de publicar o site. Um banco existente mantém os usuários já cadastrados.

## Publicação
O projeto inclui `render.yaml` e `Procfile` para facilitar a publicação. Configure `SECRET_KEY` como segredo forte e `DATABASE_PATH=/var/data/merenda.db` em hospedagem com disco persistente. Não publique credenciais reais no GitHub. O endereço público só existirá depois de conectar o repositório à hospedagem e concluir a implantação.

## Estrutura
- `templates/`: páginas HTML
- `static/style.css`: estilos responsivos
- `static/js/script.js`: interações no navegador
- `app.py`: rotas, autenticação e autorização
- `merenda.db`: banco SQLite criado automaticamente
