# Pipeline CI/CD — GitHub Actions

Aplicação web simples (gerador de frases) usada como veículo para uma **pipeline de CI/CD completa no GitHub Actions**, com 8 jobs automatizados a cada push ou pull request na branch `main`.

**Demo:** https://dark70941.github.io/projetodevopspipeline/
**Relatório completo da pipeline:** [docs/RELATORIO-PIPELINE.md](docs/RELATORIO-PIPELINE.md)

## O que a pipeline faz

| Job | O que executa |
| --- | --- |
| Build | Valida e converte `config/app.yml` para JSON com yq |
| Test | Testes automatizados com Jest |
| Quality | Análise de qualidade com ESLint |
| Security | SAST com Gosec e auditoria de dependências (npm audit), relatório SARIF |
| Package | Empacotamento da aplicação |
| Deploy | Publicação no GitHub Pages |
| Smoke Test | Validação pós-deploy com programa em Go |
| Release | Atualização de `build-info.json` |

## Tecnologias

JavaScript, HTML, CSS, Node.js, Jest, ESLint, Go (validador), GitHub Actions.

## Como rodar localmente

Abra `index.html` no navegador ou sirva a pasta com qualquer servidor estático. Para os testes:

```bash
npm install
npm test
```

Projeto desenvolvido na disciplina de Integração e Entrega Contínua (DevOps) da FATEC Sorocaba.
