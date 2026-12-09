# 🚀 API Flask com Pipeline CI/CD

[![CI/CD](https://github.com/rafaelferracinidev/LAB-API-DevOps-Final/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/rafaelferracinidev/LAB-API-DevOps-Final/actions/workflows/ci-cd.yml)
![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-API-000000?logo=flask)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?logo=githubactions&logoColor=white)
![Render](https://img.shields.io/badge/Deploy-Render-46E3B7?logo=render&logoColor=black)

API REST em **Flask** criada para demonstrar uma esteira de **Integração e Entrega Contínua**: a cada push na `main`, os testes rodam no GitHub Actions e, só se passarem, o deploy é disparado automaticamente no Render.

🔗 **API no ar:** https://lab-api-devops-final.onrender.com · **Swagger:** https://lab-api-devops-final.onrender.com/swagger
> Hospedagem gratuita: a primeira requisição pode levar ~1 minuto enquanto o servidor acorda.

## 🔄 Como funciona a pipeline
```
push na main ──> [build-and-test] ──(testes ok)──> [deploy] ──> Render
                  instala deps                      dispara o
                  roda pytest                       Deploy Hook
```
1. **build-and-test**: instala as dependências com cache do pip e roda os testes com pytest.
2. **deploy**: só executa se o job anterior passar (`needs`). Chama o Deploy Hook do Render, guardado como **secret** do repositório, e usa um **environment** de produção.

Se um teste falha, nada vai para produção.

## 📡 Endpoints
| Método | Rota | Descrição |
|---|---|---|
| GET | `/` | Health check (`{"message": "API is running"}`) |
| GET | `/items` | Lista de itens |
| POST | `/login` | Gera um token JWT |
| GET | `/protected` | Rota protegida (exige `Authorization: Bearer <token>`) |
| GET | `/swagger` | Documentação interativa |

## 🧪 Testes
- Caminho feliz: `/items` retorna 200 e o conteúdo esperado
- Erro: `/protected` sem token retorna 401
- Autenticação: `/login` gera um `access_token`

## 🚀 Como rodar localmente
```bash
git clone https://github.com/rafaelferracinidev/LAB-API-DevOps-Final.git
cd LAB-API-DevOps-Final
pip install -r requirements.txt
python app.py            # http://localhost:1313
pytest                   # roda os testes
```
Ou com Docker: `docker compose up --build`

## 🧱 Stack
Python · Flask · Flask-JWT-Extended · Swagger UI · pytest · Gunicorn · Docker · GitHub Actions · Render

---
Projeto final da disciplina de DevOps (ADS, Impacta) · **Rafael Ferracini** · [LinkedIn](https://www.linkedin.com/in/rafael-ferracini-b7b571143)
