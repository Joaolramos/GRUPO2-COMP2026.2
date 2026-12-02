# Publicação da documentação no fork

A documentação será publicada no fork **Joaolramos/GRUPO2-COMP2026.2**, separado do repositório original. A configuração foi adaptada em **02/12/2026**. Os registros históricos da disciplina continuam apontando para suas fontes originais.

## Estrutura

| Caminho | Função |
| --- | --- |
| `docs/conteudo/` | Páginas, imagens e evidências |
| `docs/mkdocs.yml` | Configuração, navegação e endereço do fork |
| `docs/requirements.txt` | Versões do MkDocs e Material |
| `docs/site/` | HTML gerado, ignorado pelo Git |
| `.github/workflows/docs.yml` | Build e publicação no GitHub Pages |
| `README.md` | Apresentação do fork e fotos da equipe |

## 1. Ativar o Pages no fork

1. Abra [Settings → Pages do seu fork](https://github.com/Joaolramos/GRUPO2-COMP2026.2/settings/pages).
2. Em **Build and deployment → Source**, selecione **GitHub Actions**.
3. O workflow já está preparado; não é necessário escolher um modelo adicional.
4. Abra a aba [Actions do fork](https://github.com/Joaolramos/GRUPO2-COMP2026.2/actions). Se o GitHub solicitar a habilitação dos workflows, habilite-os.

## 2. Conferir o destino e registrar os arquivos

No terminal, entre na cópia local do fork:

```bash
cd /home/joao/Documentos/comp_pessoal/GRUPO2-COMP2026.2
git remote -v
git branch --show-current
git status --short
```

Confirme que **origin** aponta para `https://github.com/Joaolramos/GRUPO2-COMP2026.2.git` e a branch é **main**. O remote `upstream` aponta para o projeto original; ele não é usado neste procedimento.

Os arquivos copiados ainda precisam entrar em um commit do fork:

```bash
git add README.md docs .github/workflows/docs.yml
git diff --cached --stat
git commit -m "docs: configura documentacao e GitHub Pages no fork"
git push origin main
```

O `git add docs` registra também a reorganização dos arquivos antigos dentro de `docs/conteudo/`. A pasta `docs/site/` fica excluída pelo `docs/.gitignore`. Não é necessário copiar o histórico da branch antiga ou abrir PR para o repositório original.

Se você já tiver feito esse commit, use `git status` e envie apenas com `git push origin main`; não crie um commit vazio. Se houver uma regra protegendo a `main` do seu fork, use uma branch e um PR cujo repositório de destino também seja **Joaolramos/GRUPO2-COMP2026.2**.

## 3. Acompanhar a publicação

1. Após o push, abra [Actions → Documentação](https://github.com/Joaolramos/GRUPO2-COMP2026.2/actions/workflows/docs.yml).
2. Aguarde os jobs **build** e **deploy** ficarem verdes.
3. Se não houver execução automática, use **Run workflow**, selecione **main** e execute. O arquivo do workflow precisa já estar na `main` remota.
4. Abra a URL mostrada pelo job de deploy ou em **Settings → Pages**.

**Endereço esperado:** [joaolramos.github.io/GRUPO2-COMP2026.2/](https://joaolramos.github.io/GRUPO2-COMP2026.2/).

A configuração local e o commit, sozinhos, não publicam o site: são necessários o push, a ativação do Pages e uma execução bem-sucedida do workflow. O workflow usa as permissões automáticas `pages: write` e `id-token: write`; não exige um secret personalizado.

## Executar localmente

Na raiz do fork:

```bash
python3 -m venv docs/.venv
source docs/.venv/bin/activate
python -m pip install -r docs/requirements.txt
python -m mkdocs serve -f docs/mkdocs.yml
```

Abra o endereço exibido no terminal. Para validar o build:

```bash
python -m mkdocs build --strict -f docs/mkdocs.yml
```

Edite os arquivos em `docs/conteudo/`; o HTML de `docs/site/` é recriado a cada build.

## Problemas comuns

| Problema | Ação |
| --- | --- |
| Workflow não aparece | Envie `.github/workflows/docs.yml` à main do fork e confira se Actions está habilitado |
| Erro no build | Abra o log de `build` e corrija o erro indicado |
| Erro em configure-pages | Selecione GitHub Actions em Settings → Pages do fork e execute novamente |
| Deploy aguardando aprovação | Confira as regras do ambiente `github-pages` do fork |
| Erro de autenticação no push | Autentique o Git com a sua conta, com acesso de escrita ao fork |
| Push rejeitado por atualização remota | Confira as mudanças remotas antes de integrar; não use force push |
| 404 no site | Confirme se `deploy` terminou e use a URL retornada pelo Pages |

Fontes: [origem de publicação do GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) e [habilitação de workflows](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows).
