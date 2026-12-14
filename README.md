# 🚀 Repositório de Fluxos de Automação n8n

Coleção de fluxos de trabalho e agentes de inteligência artificial construídos no **n8n** para automação comercial, atendimento hoteleiro multimeios, catálogo de produtos, contratos inteligentes e operações.

---

## 📁 Estrutura de Pastas

```text
Fluxos_GitHub/
├── 01_Hotel_SIA/                         # Suíte de Atendimento e Reservas Hoteleiras
│   ├── PROD_SIA_GH_Chatbot_Atendente.json
│   ├── PROD_SIA_GH_Agente_de_Atendimento.json
│   ├── PROD_SIA_GH_Tool_Catalogo_Quartos.json
│   ├── PROD_SIA_GH_Tool_Consultar_Reserva.json
│   ├── PROD_SIA_GH_Tool_Criar_Reserva.json
│   ├── PROD_SIA_GH_Tool_Verificar_Disponibilidade.json
│   ├── PROD_SIA_GH_Webhook_Asaas_Monitoramento.json
│   └── ... (Sub-fluxos e versões modulares)
│
├── 02_Supermercado_e_Utilidades/         # Catálogos e Integrações de E-commerce / WhatsApp
│   └── n8n_Utilidades_workflow_patched.json
│
├── 03_Contratos_e_Documentos/            # Geração e Análise de Contratos com Gemini AI
│   ├── workflow_n8n_contratos.json
│   └── workflow_n8n_contratos_gemini.json
│
└── 04_Manutencao_e_Operacional/          # Rotinas Operacionais e Agendamentos
    ├── workflow_corrigido.json
    ├── workflow_final.json
    └── workflow_teste_horario.json
```

---

## ⚙️ Como Importar no n8n

1. Abra sua instância do **n8n**.
2. Clique no menu superior direito do editor e selecione **"Import from File..."** (ou arraste o arquivo `.json` diretamente para a tela).
3. Após importar:
   * Associe as credenciais correspondentes no menu de credenciais do nó (ex: Google Gemini, Meta API, Asaas).
   * Verifique as URLs de Webhook para adequar ao seu domínio.

---

## 🔒 Segurança e Boas Práticas

* Todos os fluxos neste repositório foram **higienizados** e utilizam placeholders padrão (`SEU_META_ACCESS_TOKEN`, `SEU_HELENA_API_TOKEN`, etc.).
* **Nunca** adicione chaves de produção diretamente nos cabeçalhos dos nós. Utilize as credenciais nativas do n8n (**Header Auth** ou **Credential Store**) ou variáveis de ambiente com `$env.NOME_DA_VARIAVEL`.

---

## 📄 Licença
MIT — veja o arquivo [LICENSE](LICENSE).
