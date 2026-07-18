=== "in") tIn += amt; else tOut += amt; }
        if (monthKey(r.date || "") === month) { if (r.type === "in") mIn += amt; else mOut += amt; }
      });
      $("sumTodayIn").innerText = fmtINR(tIn);
      $("sumTodayOut").innerText = fmtINR(tOut);
      $("sumMonthIn").innerText = fmtINR(mIn);
      $("sumMonthOut").innerText = fmtINR(mOut);
      $("sumBalance").innerText = fmtINR(bal);
    }

    function renderCash() {
      refreshDataLists();
      applyFilter();
    }

    // Project Management
    let editProjectId = null;

    function saveProject() {
      const name = $("pName").value.trim();
      const budget = parseFloat($("pBudget").value) || 0;
      const advance = parseFloat($("pAdvance").value) || 0;
      const status = $("pStatus").value;
      
      if (!name) { alert("Enter a project name"); return; }

      if (editProjectId) {
        const p = db.projects.find(x => x.id === editProjectId);
        if (p) { 
          p.name = name; 
          p.budget = budget; 
          p.advance = advance; 
          p.status = status; 
        }
        editProjectId = null;
      } else {
        db.projects.push({ 
          id: crypto.randomUUID ? crypto.randomUUID() : String(Date.now()), 
          name, 
          budget, 
          advance, 
          status 
        });
      }
      saveDB();
      clearProjectForm();
    }
    
    function clearProjectForm() {
      editProjectId = null;
      $("pName").value = "";
      $("pBudget").value = "";
      $("pAdvance").value = "";
      $("pStatus").value = "ongoing";
    }

    function editProject(id) {
      const p = db.projects.find(x => x.id === id);
      if (!p) return;
      editProjectId = p.id;
      $("pName").value = p.name || "";
      $("pBudget").value = p.budget || "";
      $("pAdvance").value = p.advance || "";
      $("pStatus").value = p.status || "ongoing";
      document.querySelector('[data-tab="projects"]').click();
    }

    function deleteProject(id) {
      if (!confirm("Delete this project?")) return;
      db.projects = db.projects.filter(p => p.id !== id);
      saveDB();
    }

    function renderProjects() {
      const tbody = document.querySelector("#tblProjects tbody");
      // Calculate derived totals from cash book entries based on site matching
      const mapped = db.projects.map(p => {
        let income = 0, expenses = 0;
        db.entries.forEach(e => {
          if (e.site && e.site.toLowerCase() === p.name.toLowerCase()) {
            if (e.type === "in") income += e.amount;
            else expenses += e.amount;
          }
        });
        const profit = income - expenses;
        return { ...p, income, expenses, profit };
      });

      tbody.innerHTML = mapped.map(p => {
        const profitClass = p.profit >= 0 ? "profit pos" : "profit neg";
        return `
          <tr>
            <td>${esc(p.name)}</td>
            <td>${p.status}</td>
            <td class="right">${fmtINR(p.budget)}</td>
            <td class="right amount in">${fmtINR(p.advance)}</td>
            <td class="right amount in">${fmtINR(p.income)}</td>
            <td class="right amount out">${fmtINR(p.expenses)}</td>
            <td class="right ${profitClass}" style="font-weight: bold;">${fmtINR(p.profit)}</td>
            <td>
              <button class="secondary" onclick="editProject('${p.id}')" style="padding:6px 10px; margin-right:4px;">Edit</button>
              <button class="danger" onclick="deleteProject('${p.id}')" style="padding:6px 10px;">Delete</button>
            </td>
          </tr>
        `;
      }).join("");
    }

    // Export Data to CSV
    function downloadCSV(csv, filename) {
      const blob = new Blob([csv], { type: 'text/csv' });
      const url = window.URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = filename;
      a.click();
      window.URL.revokeObjectURL(url);
    }

    function exportCashCSV() {
      let csv = "Date,Type,Party,Site,Category,Amount,Notes\n";
      db.entries.forEach(e => {
        const type = e.type === "in" ? "In" : "Out";
        csv += `"${e.date}","${type}","${esc(e.party||"")}","${esc(e.site||"")}","${e.category}","${e.amount}","${esc(e.notes||"")}"\n`;
      });
      downloadCSV(csv, "CashBook_Export.csv");
    }

    function exportProjectsCSV() {
      let csv = "Project,Status,Budget,Advance,Total Income,Total Expenses,Profit\n";
      db.projects.forEach(p => {
        let income = 0, expenses = 0;
        db.entries.forEach(e => {
          if (e.site && e.site.toLowerCase() === p.name.toLowerCase()) {
            if (e.type === "in") income += e.amount;
            else expenses += e.amount;
          }
        });
        const profit = income - expenses;
        csv += `"${esc(p.name)}","${p.status}","${p.budget||0}","${p.advance||0}","${income}","${expenses}","${profit}"\n`;
      });
      downloadCSV(csv, "Projects_Export.csv");
    }

    // Event Listeners Initialization
    $("btnAdd").onclick = addEntry;
    $("btnClear").onclick = () => { 
      $("fAmount").value=""; 
      $("fParty").value=""; 
      $("fSite").value=""; 
      $("fNotes").value=""; 
      setDefaultDate(); 
    };
    $("btnFilter").onclick = applyFilter;
    $("btnExportCSV").onclick = exportCashCSV;
    $("btnClearAll").onclick = clearAll;
    
    $("btnSaveProject").onclick = saveProject;
    $("btnClearProject").onclick = clearProjectForm;
    $("btnExportProjectsCSV").onclick = exportProjectsCSV;

    // Boot App
    setDefaultDate();
    renderCash();
    renderProjects();
  </script>
</body>
</html>
