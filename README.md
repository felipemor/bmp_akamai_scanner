# 🔍 BMP Path & Subdomain Scanner

Este script realiza **enumeração de subdomínios** e **varredura de endpoints críticos** (login, API, admin, upload, etc.), verificando se estão configurados com **BMP (Bot Manager Protection)** na Akamai.  
Ele também coleta parâmetros de formulários, classifica endpoints por risco e salva os resultados em **CSV** para análise.

---

## 📋 Funcionalidades
- **Enumeração de subdomínios** usando o `subfinder`.
- **Geração automática de URLs** a partir de caminhos comuns (`/login`, `/api`, `/admin`, etc.).
- **Varredura HTTP GET e POST** com verificação:
  - Configuração de **Akamai BMP**.
  - Presença de **cookies**.
  - Classificação por tipo de página e risco.
  - Detecção de parâmetros de formulários (`<input name="...">`).
- **Execução multithread** para acelerar o scan.
- **Saída estruturada em CSV** para fácil análise.

---

## 📂 Estrutura de Arquivos
```
project/
│── bmp_scan.py               # Script principal
│── puturls.txt               # Lista de domínios raiz (entrada)
│── domains.txt               # Subdomínios enumerados (gerado pelo script)
│── bmp_scan_results.csv      # Resultados finais do scan
│── subdomain_enum/subfinder  # Binário do subfinder (necessário)
```

---

## ⚙️ Pré-requisitos
- **Python 3.8+**
- **Instalar dependências:**
```bash
pip install requests beautifulsoup4 tqdm
```
- **Subfinder instalado** e disponível em:
```
subdomain_enum/subfinder
```
Baixar em: [https://github.com/projectdiscovery/subfinder](https://github.com/projectdiscovery/subfinder)

---

## 🛠 Como usar

1️⃣ **Adicionar domínios raiz** em `puturls.txt` (um por linha):
```
exemplo.com
empresa.com.br
```

2️⃣ **Executar o script**:
```bash
python bmp_scan.py
```

3️⃣ **Saída esperada**:
- `domains.txt` → lista de subdomínios encontrados.
- `bmp_scan_results.csv` → relatório final com classificação de risco e status.

---

## 📊 Classificação de Endpoints

| Tipo           | Prioridade | Descrição                               | Impacto |
|----------------|-----------|-----------------------------------------|---------|
| Autenticação   | Alta      | Pontos de login e registro              | Alto    |
| API            | Média     | Endpoints de API REST/GraphQL           | Médio   |
| Admin          | Alta      | Áreas administrativas                   | Alto    |
| Upload         | Média     | Upload de arquivos                      | Médio   |
| Outro          | Baixa     | Páginas comuns                          | Baixo   |

---

## 📄 Exemplo de Saída CSV

```csv
Configurado BMP,Tipo de Página,Prioridade,Justificativa,Impacto do Abuso,Endpoint,Resource,Entry point,Cookie,Exposta Publicamente?,Precisa estar exposta ?,Recomenda Monitoramento?,Aplicar BMP?,Method,Telemetry Type,Operation type,Parameters 1,Parameters 2,Body type,Status
Sim,Autenticação,Alta,Ponto de entrada para login,Alto,https://login.exemplo.com/login,login.exemplo.com/login,/login,Sim,Sim,Sim,Sim,Sim,GET,Standard,Read,username,password,,200
Não,API,Média,Endpoint de API,Médio,https://api.exemplo.com/api/v1,api.exemplo.com/api/v1,/api/v1,Não,Sim,Sim,Sim,Não,POST,Standard,Read,cpf,token,,200
Sim,Admin,Alta,Área administrativa,Alto,https://painel.exemplo.com/admin,painel.exemplo.com/admin,/admin,Sim,Sim,Sim,Sim,Sim,GET,Standard,Read,,,200
Não,Upload,Média,Endpoint de upload,Médio,https://upload.exemplo.com/file/upload,upload.exemplo.com/file/upload,/file/upload,Não,Sim,Não,Não,Não,POST,Standard,Read,file,csrf_token,,200
```

📌 **Legenda das colunas:**
- **Configurado BMP** → Se o domínio está protegido pelo Bot Manager Protection da Akamai.
- **Tipo de Página** → Classificação do endpoint (Login, API, Admin, etc.).
- **Prioridade** → Nível de urgência para análise.
- **Justificativa** → Motivo da classificação.
- **Impacto do Abuso** → Potencial dano se explorado.
- **Parameters 1 / Parameters 2** → Principais campos de formulário detectados.
- **Method** → Método HTTP usado (GET ou POST).
- **Status** → Código HTTP retornado.

---

## 🚀 Exemplo de Execução

```bash
$ python bmp_scan.py
[i] Enumerando subdomínios de: exemplo.com
[+] 45 subdomínios salvos em domains.txt
[i] Total de URLs a escanear (com GET e POST): 3200
Scanning URLs: 100%|█████████████████████| 3200/3200 [01:45<00:00, 30.34it/s]
[+] Scan completo. Resultados salvos em: bmp_scan_results.csv
```

---

## ⚠️ Avisos
- O script **desabilita verificação SSL** (`verify=False`) para evitar bloqueios, mas isso pode gerar falsos positivos.
- Requer **permissão para escanear** os domínios (uso ético e autorizado).
- Pode gerar **alto tráfego** dependendo do número de subdomínios e paths.

---

## 📄 Licença
Uso livre para fins educacionais e auditoria interna.  
Não utilize para varreduras não autorizadas.
