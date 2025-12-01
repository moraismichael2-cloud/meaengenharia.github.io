<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>CRM de Processos - Eng. Michael</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: Arial, sans-serif;
      background: #f5f7fb;
      color: #111827;
      padding: 20px;
    }
    h1 { margin-bottom: 10px; }
    h2 { margin: 15px 0 8px; }
    .layout {
      display: grid;
      grid-template-columns: 1.2fr 2fr;
      gap: 20px;
      align-items: flex-start;
    }
    .card {
      background: #ffffff;
      border-radius: 10px;
      padding: 15px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.08);
      margin-bottom: 15px;
    }
    label {
      font-size: 0.85rem;
      display: block;
      margin-top: 8px;
      margin-bottom: 3px;
    }
    input, select, textarea {
      width: 100%;
      padding: 6px 8px;
      border-radius: 6px;
      border: 1px solid #d1d5db;
      font-size: 0.9rem;
    }
    textarea { min-height: 60px; resize: vertical; }
    button {
      padding: 8px 12px;
      border-radius: 999px;
      border: none;
      cursor: pointer;
      font-size: 0.9rem;
      margin-top: 10px;
    }
    .btn-primary {
      background: #0f3d91;
      color: #fff;
    }
    .btn-secondary {
      background: #e5e7eb;
      color: #111827;
      margin-left: 5px;
    }
    .filtros {
      display: flex;
      gap: 10px;
      align-items: center;
      margin-bottom: 10px;
      flex-wrap: wrap;
    }
    .lista-processos {
      max-height: 70vh;
      overflow-y: auto;
    }
    .processo {
      border-left: 4px solid #0f3d91;
    }
    .processo-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      gap: 10px;
    }
    .processo-header h3 {
      font-size: 1rem;
    }
    .tag {
      font-size: 0.7rem;
      padding: 2px 6px;
      border-radius: 999px;
      background: #e5e7eb;
    }
    .meta {
      font-size: 0.8rem;
      color: #4b5563;
      margin-top: 3px;
    }
    .docs {
      margin-top: 6px;
      font-size: 0.8rem;
    }
    .docs ul {
      margin-top: 3px;
      padding-left: 16px;
    }
    .campo-inline {
      display: flex;
      gap: 5px;
      margin-top: 5px;
    }
    a.link-doc {
      color: #0f3d91;
      text-decoration: none;
    }
    a.link-doc:hover {
      text-decoration: underline;
    }
    .small-label {
      font-size: 0.75rem;
      color: #6b7280;
    }
  </style>
</head>
<body>

  <h1>CRM de Processos – Eng. Michael</h1>
  <p style="margin-bottom: 15px; font-size: 0.9rem;">
    Controle de processos, etapas e documentos (protótipo local).
  </p>

  <div class="layout">
    <!-- LADO ESQUERDO: FORMULÁRIO -->
    <div>
      <div class="card">
        <h2>Novo processo</h2>
        <label>Número / ID do processo</label>
        <input id="proc-id" placeholder="Ex.: 2025-001, Laudo 37/2025">

        <label>Tipo</label>
        <select id="proc-tipo">
          <option value="Perícia">Perícia</option>
          <option value="Vistoria">Vistoria</option>
          <option value="Regularização">Regularização</option>
          <option value="Controle tecnológico">Controle tecnológico</option>
          <option value="Outro">Outro</option>
        </select>

        <label>Cliente / Parte</label>
        <input id="proc-cliente" placeholder="Nome do cliente, condomínio, empresa...">

        <label>Contato do cliente</label>
        <input id="proc-contato" placeholder="Telefone, e-mail...">

        <label>Etapa atual</label>
        <select id="proc-etapa">
          <option value="Prospecção">Prospecção</option>
          <option value="Proposta enviada">Proposta enviada</option>
          <option value="Aguardando documentos">Aguardando documentos</option>
          <option value="Em execução">Em execução</option>
          <option value="Laudo entregue">Laudo entregue</option>
          <option value="Faturado / Encerrado">Faturado / Encerrado</option>
          <option value="Arquivado / Cancelado">Arquivado / Cancelado</option>
        </select>

        <label>Prazo principal</label>
        <input type="date" id="proc-prazo">

        <label>Responsável</label>
        <input id="proc-responsavel" placeholder="Você ou outro responsável">

        <label>Observações</label>
        <textarea id="proc-obs" placeholder="Resumo do caso, pontos de atenção, decisões importantes..."></textarea>

        <button class="btn-primary" onclick="adicionarProcesso()">Salvar processo</button>
        <button class="btn-secondary" onclick="limparFormulario()">Limpar</button>
      </div>

      <div class="card">
        <h2>Exportar / Backup</h2>
        <p class="small-label">
          Aqui você copia o JSON com todos os processos para salvar em arquivo, ou cola de volta se quiser restaurar.
        </p>
        <textarea id="backup-json" style="margin-top: 5px; min-height: 80px;"></textarea>
        <button class="btn-secondary" onclick="exportarJSON()">Gerar JSON</button>
        <button class="btn-secondary" onclick="importarJSON()">Importar JSON</button>
      </div>
    </div>

    <!-- LADO DIREITO: LISTA DE PROCESSOS -->
    <div>
      <div class="card">
        <div class="filtros">
          <div>
            <span class="small-label">Filtrar por etapa:</span><br>
            <select id="filtro-etapa" onchange="renderizarProcessos()">
              <option value="">Todas</option>
              <option value="Prospecção">Prospecção</option>
              <option value="Proposta enviada">Proposta enviada</option>
              <option value="Aguardando documentos">Aguardando documentos</option>
              <option value="Em execução">Em execução</option>
              <option value="Laudo entregue">Laudo entregue</option>
              <option value="Faturado / Encerrado">Faturado / Encerrado</option>
              <option value="Arquivado / Cancelado">Arquivado / Cancelado</option>
            </select>
          </div>
          <div>
            <span class="small-label">Buscar por cliente / ID:</span><br>
            <input id="filtro-busca" oninput="renderizarProcessos()" placeholder="Digite parte do nome ou ID...">
          </div>
        </div>
      </div>

      <div id="lista" class="lista-processos"></div>
    </div>
  </div>

  <script>
    let processos = JSON.parse(localStorage.getItem("crm_processos") || "[]");

    function salvarLocal() {
      localStorage.setItem("crm_processos", JSON.stringify(processos));
    }

    function adicionarProcesso() {
      const id = document.getElementById("proc-id").value.trim();
      if (!id) {
        alert("Preencha o ID do processo.");
        return;
      }

      const processo = {
        id,
        tipo: document.getElementById("proc-tipo").value,
        cliente: document.getElementById("proc-cliente").value.trim(),
        contato: document.getElementById("proc-contato").value.trim(),
        etapa: document.getElementById("proc-etapa").value,
        prazo: document.getElementById("proc-prazo").value,
        responsavel: document.getElementById("proc-responsavel").value.trim(),
        obs: document.getElementById("proc-obs").value.trim(),
        documentos: [] // lista de {descricao, link}
      };

      // se já existir processo com mesmo ID, sobrescreve
      const idx = processos.findIndex(p => p.id === processo.id);
      if (idx >= 0) {
        processos[idx] = processo;
      } else {
        processos.push(processo);
      }

      salvarLocal();
      limparFormulario();
      renderizarProcessos();
    }

    function limparFormulario() {
      document.getElementById("proc-id").value = "";
      document.getElementById("proc-tipo").value = "Perícia";
      document.getElementById("proc-cliente").value = "";
      document.getElementById("proc-contato").value = "";
      document.getElementById("proc-etapa").value = "Prospecção";
      document.getElementById("proc-prazo").value = "";
      document.getElementById("proc-responsavel").value = "";
      document.getElementById("proc-obs").value = "";
    }

    function mudarEtapa(id, novaEtapa) {
      const proc = processos.find(p => p.id === id);
      if (!proc) return;
      proc.etapa = novaEtapa;
      salvarLocal();
      renderizarProcessos();
    }

    function adicionarDocumento(id) {
      const descricaoInput = document.getElementById("doc-desc-" + id);
      const linkInput = document.getElementById("doc-link-" + id);
      const desc = descricaoInput.value.trim();
      const link = linkInput.value.trim();
      if (!desc || !link) {
        alert("Preencha descrição e link do documento.");
        return;
      }

      const proc = processos.find(p => p.id === id);
      if (!proc) return;

      proc.documentos.push({ descricao: desc, link });
      descricaoInput.value = "";
      linkInput.value = "";
      salvarLocal();
      renderizarProcessos();
    }

    function removerProcesso(id) {
      if (!confirm("Remover este processo?")) return;
      processos = processos.filter(p => p.id !== id);
      salvarLocal();
      renderizarProcessos();
    }

    function renderizarProcessos() {
      const lista = document.getElementById("lista");
      lista.innerHTML = "";

      const filtroEtapa = document.getElementById("filtro-etapa").value;
      const filtroBusca = document.getElementById("filtro-busca").value.toLowerCase();

      let filtrados = processos;

      if (filtroEtapa) {
        filtrados = filtrados.filter(p => p.etapa === filtroEtapa);
      }

      if (filtroBusca) {
        filtrados = filtrados.filter(p =>
          p.id.toLowerCase().includes(filtroBusca) ||
          (p.cliente || "").toLowerCase().includes(filtroBusca)
        );
      }

      if (filtrados.length === 0) {
        lista.innerHTML = "<div class='card'><p style='font-size:0.9rem;'>Nenhum processo encontrado.</p></div>";
        return;
      }

      filtrados.forEach(p => {
        const div = document.createElement("div");
        div.className = "card processo";

        const prazoFmt = p.prazo ? new Date(p.prazo + "T00:00").toLocaleDateString("pt-BR") : "—";

        div.innerHTML = `
          <div class="processo-header">
            <div>
              <h3>${p.id} <span class="tag">${p.tipo}</span></h3>
              <div class="meta">
                Cliente: <strong>${p.cliente || "-"}</strong><br>
                Responsável: ${p.responsavel || "-"}
              </div>
            </div>
            <div style="text-align:right; font-size:0.8rem;">
              <div>Etapa:</div>
              <select onchange="mudarEtapa('${p.id}', this.value)">
                ${[
                  "Prospecção",
                  "Proposta enviada",
                  "Aguardando documentos",
                  "Em execução",
                  "Laudo entregue",
                  "Faturado / Encerrado",
                  "Arquivado / Cancelado"
                ].map(et => `<option value="${et}" ${p.etapa === et ? "selected" : ""}>${et}</option>`).join("")}
              </select>
              <div style="margin-top:4px;">Prazo: <strong>${prazoFmt}</strong></div>
              <button class="btn-secondary" style="margin-top:6px;" onclick="removerProcesso('${p.id}')">Remover</button>
            </div>
          </div>
          <div style="margin-top:6px; font-size:0.85rem;">
            <strong>Contato:</strong> ${p.contato || "-"}
          </div>
          <div style="margin-top:4px; font-size:0.85rem;">
            <strong>Observações:</strong> ${p.obs || "-"}
          </div>
          <div class="docs">
            <strong>Documentos:</strong>
            ${p.documentos && p.documentos.length > 0
              ? `<ul>${p.documentos.map(d => `
                  <li>
                    ${d.descricao} –
                    <a class="link-doc" href="${d.link}" target="_blank">abrir</a>
                  </li>`).join("")}</ul>`
              : "<div>Nenhum documento cadastrado.</div>"
            }
            <div class="campo-inline">
              <input id="doc-desc-${p.id}" placeholder="Descrição (ex.: contrato, laudo, fotos)">
              <input id="doc-link-${p.id}" placeholder="Link (Drive, OneDrive, etc.)">
              <button class="btn-primary" style="padding:6px 10px;" onclick="adicionarDocumento('${p.id}')">+</button>
            </div>
          </div>
        `;

        lista.appendChild(div);
      });
    }

    function exportarJSON() {
      document.getElementById("backup-json").value = JSON.stringify(processos, null, 2);
    }

    function importarJSON() {
      try {
        const texto = document.getElementById("backup-json").value;
        const dados = JSON.parse(texto);
        if (!Array.isArray(dados)) throw new Error();
        processos = dados;
        salvarLocal();
        renderizarProcessos();
        alert("Dados importados com sucesso.");
      } catch (e) {
        alert("JSON inválido. Verifique o conteúdo.");
      }
    }

    // render inicial
    renderizarProcessos();
  </script>

</body>
</html>
