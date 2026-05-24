# Especificação Técnica: Coletor de Dados Offline (Parte B)
> **Finalidade:** Captura ativa e humanizada de leads na Feira Inter Solar 2026 através de dispositivo dedicado, operando 100% em modo offline (sem dependência de Wi-Fi ou 4G), com posterior descarga local via USB para o funil de vendas.

## 📋 Tabela de Especificações Técnicas (Hardware e Compra)

| Componente | Requisito Mínimo Recomendado | Justificativa Técnica / Uso no Aplicativo |
| :--- | :--- | :--- |
| **Tipo de Dispositivo** | Coletor de Dados Portátil / PDA Android | Garante o uso de um aparelho robusto e dedicado, evitando o uso de celulares pessoais da equipe. |
| **Sistema Operacional** | Android 8.1 ou superior | Permite que o Claude Code gere um aplicativo padrão (`.apk`) leve e compatível com o ecossistema. |
| **Mecanismo de Leitura** | Scanner Imager 2D (Físico) | **Obrigatório.** Leitores 1D leem apenas código de barras. O leitor precisa ser **2D** para decodificar os **QR Codes** dos crachás. |
| **Processamento e RAM** | Quad-Core + 2 GB de RAM | Suficiente para rodar o aplicativo de captura de forma fluida, sem travamentos na frente do visitante. |
| **Armazenamento Interno**| 16 GB | Espaço de sobra. Como os dados serão salvos em formato de texto (`.csv`), uma feira inteira ocupará menos de 5 MB. |
| **Conectividade Local**   | Entrada USB (Tipo-C ou Micro-USB) | Utilizada no final do dia para plugar o cabo no notebook e descarregar a lista de leads coletados. |
| **Bateria**              | 4000 mAh ou superior | Essencial para aguentar o dia todo de operação contínua na feira sem precisar ir para a tomada. |

---

## ⚙️ Arquitetura de Comunicação: Hardware x Aplicativo

### 1. Captura via Gatilho Físico (Data Capture Intent)
* O vendedor abordará o visitante com cortesia e pressionará o botão físico lateral do coletor.
* O scanner disparará o feixe de luz, lerá o QR Code e o transformará em texto puro instantaneamente.
* O aplicativo interceptará essa leitura através de um gatilho interno (`Broadcast Intent`), separando os dados do visitante (Nome, Empresa, Telefone, E-mail).

### 2. Banco de Dados Local Blindado (Modo Offline)
* Assim que o QR Code for bipado, o aplicativo validará os campos e salvará uma nova linha em um arquivo local seguro dentro da memória do aparelho (ex: `leads_offline.csv`).
* Nenhuma requisição de internet será feita. O dado fica blindado localmente.
* No final do dia, ao rodar o script `data-sync-loader.md` no computador via USB, o arquivo é importado para a planilha do Google Sheets, alimentando o funil do n8n.
