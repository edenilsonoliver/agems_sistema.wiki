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
