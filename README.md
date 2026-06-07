body {
  font-family: 'Segoe UI', 'Roboto', -apple-system, BlinkMacSystemFont, sans-serif;
  background: linear-gradient(135deg, #f5f7fa 0%, #e4e9f0 100%);
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
}

.table-container {
  background: #ffffff;
  border-radius: 20px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.12), 0 8px 24px rgba(0, 0, 0, 0.06);
  padding: 32px;
  max-width: 960px;
  width: 100%;
}

h1 {
  text-align: center;
  font-size: 26px;
  font-weight: 700;
  color: #1a1a2e;
  margin-bottom: 8px;
}

.subtitle {
  text-align: center;
  font-size: 15px;
  color: #6b7280;
  margin-bottom: 28px;
}

table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  border-radius: 14px;
  overflow: hidden;
  font-size: 15px;
}

th, td {
  padding: 16px 18px;
  text-align: left;
  vertical-align: top;
  border-bottom: 1px solid #e5e7eb;
}

th {
  font-weight: 700;
  font-size: 16px;
  color: #ffffff;
  user-select: none;
}

th:first-child { background: #2c3e50; }
th:nth-child(2) { background: #1a3a5c; }  /* тёмно-синий */
th:nth-child(3) { background: #6b1d2a; }  /* тёмно-бордовый */

td:first-child {
  background: #f8fafc;
  font-weight: 600;
  color: #1e293b;
  border-right: 1px solid #e5e7eb;
}

td[contenteditable="true"] {
  background: #f3f4f6;
  border: 2px dashed #d1d5db;
  cursor: text;
  outline: none;
  min-height: 48px;
  border-radius: 6px;
  transition: border-color 0.25s ease, background-color 0.25s ease, box-shadow 0.25s ease;
}

td[contenteditable="true"]:hover {
  border-color: #9ca3af;
  background: #eef0f4;
}

td[contenteditable="true"]:focus {
  border-color: #3b82f6;
  border-style: solid;
  background: #ffffff;
  box-shadow: 0 0 0 4px rgba(59, 130, 246, 0.15);
}

td[contenteditable="true"]:empty::before {
  content: "Напишите ответ...";
  color: #b0b8c4;
  font-weight: 400;
  font-style: italic;
  pointer-events: none;
}

td[contenteditable="true"]:empty:focus::before { content: ""; }

.actions {
  display: flex;
  gap: 14px;
  justify-content: center;
  margin-top: 28px;
  flex-wrap: wrap;
}

.btn {
  padding: 11px 28px;
  border: none;
  border-radius: 10px;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.25s ease;
  display: inline-flex;
  align-items: center;
  gap: 8px;
}

.btn-clear {
  background: #f3f4f6;
  color: #374151;
  border: 1px solid #d1d5db;
}

.btn-clear:hover {
  background: #e5e7eb;
  transform: translateY(-1px);
}

.btn-pdf {
  background: #dc2626;
  color: #ffffff;
  border: 1px solid #b91c1c;
}

.btn-pdf:hover {
  background: #b91c1c;
  transform: translateY(-1px);
  box-shadow: 0 4px 14px rgba(220, 38, 38, 0.35);
}

.footer-note {
  text-align: center;
  margin-top: 22px;
  font-size: 14px;
  color: #6b7280;
  border-top: 1px solid #e5e7eb;
  padding-top: 20px;
}

@media print {
  body { background: white; padding: 20px; }
  .table-container { box-shadow: none; padding: 0; }
  .btn { display: none; }
  td[contenteditable="true"] { border: 1px solid #ccc; }
}# interaktiv
interaktiv
