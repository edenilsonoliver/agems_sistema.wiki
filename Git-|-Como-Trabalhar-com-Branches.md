# Trabalha normalmente na develop
git add .
git commit -m "Implementa novo módulo de indicadores"
git push origin develop

# Quando estiver pronto para publicar
git checkout main
git merge develop
git push origin main

# Cria a tag da nova versão estável
git tag -a v0.0.7 -m "Versão 0.0.7 - novo módulo de indicadores"
git push origin v0.0.7

# Trabalhando com TAGS
- Criar tag nov: git tag -a v0.0.7 -m "Descrição"
- Enviar tag pro GitHub: git push origin v0.0.7
- Ver todas as tags: git tag
- Ver versão atual: git describe --tags --abbrev=0
- Criar branch a partir de uma tag: git checkout -b hotfix/v0.0.6-fix v0.0.6

Ver a data da última versão da tag: git for-each-ref --sort=taggerdate --format '%(refname:short) - %(taggerdate:short) - %(objectname:short)' refs/tags
