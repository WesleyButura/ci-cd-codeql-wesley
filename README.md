# ci-cd-codeql-wesley
Teste de criação de pipeline DevSecOps
 Projeto CI/CD com GitHub Actions

Este repositório foi criado como parte de um estudo prático sobre Integração Contínua (CI) e Entrega Contínua (CD) utilizando o GitHub Actions.  
O objetivo é demonstrar como configurar uma pipeline completa que inclui:

    Análise de segurança com CodeQL  
    Testes automatizados com Pytest  
    Deploy simulado para ambiente de Stage



Estrutura do Projeto

- `main.py` → Código principal (função de saudação e exemplos).  
- `tests/test_main.py` → Testes automatizados para validar o funcionamento.  
- `requirements.txt` → Dependências necessárias (pytest, flake8).  
- `.github/workflows/ci-cd-pipeline.yml` → Configuração da pipeline CI/CD.  
- `.github/codeql-config.yml` → Configuração da análise de segurança.  
- `.gitignore` → Arquivos ignorados no versionamento.  
- `README.md` → Documentação do projeto.



 Como executar localmente

1. Clone o repositório:
   ```bash
   git clone <url-do-repositorio>
   cd <nome-da-pasta>