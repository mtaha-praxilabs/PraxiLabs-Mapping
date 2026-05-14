[index.html](https://github.com/user-attachments/files/27752583/index.html)
<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PraxiLabs Virtual Experiments Mapping Guide</title>
<style>
  :root {
    --blue: #1a56db; --blue-light: #e8f0fe; --blue-mid: #3b82f6;
    --green: #0e6b3f; --green-light: #dcfce7;
    --amber: #92400e; --amber-light: #fef3c7;
    --purple: #5b21b6; --purple-light: #ede9fe;
    --gray-50: #f9fafb; --gray-100: #f3f4f6; --gray-200: #e5e7eb;
    --gray-300: #d1d5db; --gray-500: #6b7280; --gray-700: #374151;
    --gray-900: #111827;
    --radius: 10px; --radius-sm: 6px;
    --shadow: 0 1px 3px rgba(0,0,0,0.1), 0 1px 2px rgba(0,0,0,0.06);
    --shadow-md: 0 4px 6px rgba(0,0,0,0.07), 0 2px 4px rgba(0,0,0,0.06);
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: 'Segoe UI', Tahoma, Arial, sans-serif; background: #f0f4f8; color: var(--gray-900); min-height: 100vh; }

  /* HEADER */
  .app-header { background: linear-gradient(135deg, #1a237e 0%, #1565c0 60%, #0288d1 100%); padding: 28px 32px 24px; color: #fff; }
  .app-header h1 { font-size: 22px; font-weight: 700; margin-bottom: 4px; }
  .app-header p { font-size: 14px; opacity: 0.85; }
  .header-meta { display: flex; gap: 20px; margin-top: 14px; flex-wrap: wrap; }
  .header-badge { background: rgba(255,255,255,0.15); border-radius: 99px; padding: 4px 14px; font-size: 12px; font-weight: 600; border: 1px solid rgba(255,255,255,0.25); }

  /* LAYOUT */
  .app-body { display: grid; grid-template-columns: 1fr; gap: 0; min-height: calc(100vh - 110px); }

  /* SIDEBAR */
  .sidebar { background: #fff; border-left: 1px solid var(--gray-200); padding: 20px 0; overflow-y: auto; }
  .sidebar-section { padding: 0 16px 8px; }
  .sidebar-label { font-size: 11px; font-weight: 700; color: var(--gray-500); letter-spacing: 0.08em; text-transform: uppercase; padding: 12px 16px 6px; display: block; }
  .fac-btn { display: flex; align-items: center; gap: 10px; width: 100%; padding: 10px 16px; border: none; background: transparent; cursor: pointer; text-align: right; font-size: 13.5px; font-weight: 500; color: var(--gray-700); border-radius: 0; transition: all 0.15s; position: relative; }
  .fac-btn:hover { background: var(--gray-50); color: var(--blue); }
  .fac-btn.active { background: var(--blue-light); color: var(--blue); font-weight: 700; }
  .fac-btn.active::before { content: ''; position: absolute; right: 0; top: 0; bottom: 0; width: 3px; background: var(--blue); border-radius: 2px 0 0 2px; }
  .fac-icon { width: 28px; height: 28px; border-radius: var(--radius-sm); display: flex; align-items: center; justify-content: center; font-size: 15px; flex-shrink: 0; }
  .fac-count { margin-right: auto; background: var(--gray-100); color: var(--gray-500); border-radius: 99px; padding: 1px 8px; font-size: 11px; font-weight: 600; }
  .fac-btn.active .fac-count { background: var(--blue-light); color: var(--blue); }
  .sidebar-divider { height: 1px; background: var(--gray-200); margin: 8px 0; }
  .top-controls { background: #fff; border-bottom: 1px solid var(--gray-200); padding: 18px 28px; display: grid; grid-template-columns: 1fr 220px auto; gap: 14px; align-items: end; }
  .language-select-wrap label { display: block; font-size: 13px; font-weight: 700; color: var(--gray-700); margin-bottom: 8px; }
  .language-dropdown { width: 100%; padding: 10px 14px; border-radius: var(--radius); border: 1.5px solid var(--gray-200); background: #fff; font-size: 14px; color: var(--gray-900); outline: none; cursor: pointer; box-shadow: var(--shadow); }
  .language-dropdown:hover { border-color: var(--blue-mid); }
  .language-dropdown:focus { border-color: var(--blue); }
  .faculty-select-wrap label { display: block; font-size: 13px; font-weight: 700; color: var(--gray-700); margin-bottom: 8px; }
  .faculty-dropdown { width: 100%; padding: 10px 14px; border-radius: var(--radius); border: 1.5px solid var(--gray-200); background: #fff; font-size: 14px; color: var(--gray-900); outline: none; cursor: pointer; box-shadow: var(--shadow); }
  .faculty-dropdown:hover { border-color: var(--blue-mid); }
  .faculty-dropdown:focus { border-color: var(--blue); }

  /* ADD COURSE PANEL */
  .add-section { padding: 12px 16px; }
  .add-btn { display: flex; align-items: center; justify-content: center; gap: 8px; width: 100%; padding: 9px 12px; border: 1.5px dashed var(--gray-300); background: transparent; cursor: pointer; text-align: right; font-size: 13px; color: var(--gray-500); border-radius: var(--radius-sm); transition: all 0.15s; }
  .add-btn:hover { border-color: var(--blue); color: var(--blue); background: var(--blue-light); }
  .top-controls .add-btn { width: auto; white-space: nowrap; padding: 10px 14px; }

  /* MAIN */
  .main { padding: 24px 28px; overflow-y: auto; }
  .course-header { display: flex; align-items: flex-start; justify-content: space-between; gap: 16px; margin-bottom: 20px; flex-wrap: wrap; }
  .course-title { font-size: 20px; font-weight: 700; color: var(--gray-900); }
  .course-subtitle { font-size: 13px; color: var(--gray-500); margin-top: 3px; }

  /* STATS */
  .stats-row { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; margin-bottom: 24px; }
  .stat-card { background: #fff; border-radius: var(--radius); padding: 14px 16px; box-shadow: var(--shadow); border: 1px solid var(--gray-200); }
  .stat-val { font-size: 26px; font-weight: 700; color: var(--gray-900); line-height: 1; }
  .stat-lbl { font-size: 12px; color: var(--gray-500); margin-top: 4px; }

  /* COURSE DROPDOWN */
  .course-select-wrap { margin-bottom: 20px; }
  .course-select-wrap label { display: block; font-size: 13px; font-weight: 700; color: var(--gray-700); margin-bottom: 8px; }
  .course-dropdown {
    width: 100%; max-width: 560px; padding: 10px 14px; border-radius: var(--radius);
    border: 1.5px solid var(--gray-200); background: #fff; font-size: 14px;
    color: var(--gray-900); outline: none; cursor: pointer; box-shadow: var(--shadow);
  }
  .course-dropdown:hover { border-color: var(--blue-mid); }
  .course-dropdown:focus { border-color: var(--blue); }

  /* CATEGORY FILTER */
  .cat-row { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 16px; align-items: center; }
  .cat-label { font-size: 12px; color: var(--gray-500); font-weight: 600; margin-left: 4px; }
  .cat-pill { padding: 4px 12px; border-radius: 99px; font-size: 12px; cursor: pointer; border: 1px solid var(--gray-200); background: #fff; color: var(--gray-600); transition: all 0.12s; }
  .cat-pill:hover { border-color: var(--blue-mid); color: var(--blue-mid); }
  .cat-pill.active { font-weight: 700; }
  .cat-pill.cat-bio.active { background: var(--green-light); color: var(--green); border-color: var(--green); }
  .cat-pill.cat-chem.active { background: var(--blue-light); color: var(--blue); border-color: var(--blue); }
  .cat-pill.cat-phys.active { background: var(--amber-light); color: var(--amber); border-color: var(--amber); }
  .cat-pill.cat-all.active { background: var(--gray-900); color: #fff; border-color: var(--gray-900); }

  /* SEARCH */
  .search-bar { display: flex; align-items: center; gap: 10px; background: #fff; border: 1.5px solid var(--gray-200); border-radius: var(--radius); padding: 8px 14px; margin-bottom: 16px; box-shadow: var(--shadow); }
  .search-bar input { border: none; outline: none; font-size: 14px; color: var(--gray-900); flex: 1; background: transparent; }
  .search-bar span { color: var(--gray-400); font-size: 16px; }

  /* EXPERIMENTS */
  .exp-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .exp-card { background: #fff; border: 1px solid var(--gray-200); border-radius: var(--radius); padding: 12px 14px; display: flex; flex-direction: column; gap: 6px; transition: all 0.15s; box-shadow: var(--shadow); }
  .exp-card:hover { border-color: var(--blue-mid); box-shadow: var(--shadow-md); transform: translateY(-1px); }
  .exp-name { font-size: 13.5px; font-weight: 600; color: var(--gray-900); line-height: 1.4; }
  .exp-footer { display: flex; align-items: center; justify-content: space-between; gap: 8px; margin-top: auto; }
  .branch-badge { font-size: 11px; font-weight: 700; padding: 3px 10px; border-radius: 99px; }
  .badge-bio { background: var(--green-light); color: var(--green); }
  .badge-chem { background: var(--blue-light); color: var(--blue); }
  .badge-phys { background: var(--amber-light); color: var(--amber); }
  .exp-cat-tag { font-size: 11px; color: var(--gray-500); }
  .exp-dur { font-size: 11px; color: var(--gray-400); font-weight: 600; }

  /* EMPTY */
  .empty-state { text-align: center; padding: 60px 20px; color: var(--gray-500); }
  .empty-state .icon { font-size: 48px; margin-bottom: 12px; }
  .empty-state p { font-size: 15px; }

  /* MODAL */
  .modal-overlay { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.45); z-index: 100; align-items: center; justify-content: center; }
  .modal-overlay.open { display: flex; }
  .modal { background: #fff; border-radius: 14px; padding: 28px; width: 520px; max-width: 95vw; box-shadow: 0 20px 60px rgba(0,0,0,0.2); direction: rtl; }
  .modal h2 { font-size: 18px; font-weight: 700; margin-bottom: 4px; }
  .modal p { font-size: 13px; color: var(--gray-500); margin-bottom: 20px; }
  .form-group { margin-bottom: 14px; }
  .form-group label { display: block; font-size: 13px; font-weight: 600; color: var(--gray-700); margin-bottom: 6px; }
  .form-group input, .form-group select { width: 100%; padding: 9px 12px; border: 1.5px solid var(--gray-200); border-radius: var(--radius-sm); font-size: 14px; outline: none; color: var(--gray-900); background: #fff; }
  .form-group input:focus, .form-group select:focus { border-color: var(--blue); }
  .custom-exp-box { border: 1px dashed var(--gray-300); border-radius: var(--radius-sm); padding: 12px; margin-bottom: 14px; background: var(--gray-50); }
  .custom-exp-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .custom-exp-grid .form-group { margin-bottom: 0; }
  .exp-checkboxes { max-height: 220px; overflow-y: auto; border: 1.5px solid var(--gray-200); border-radius: var(--radius-sm); padding: 8px; display: grid; grid-template-columns: 1fr 1fr; gap: 4px; }
  .exp-check { display: flex; align-items: center; gap: 7px; padding: 5px 6px; border-radius: 5px; cursor: pointer; font-size: 12.5px; }
  .exp-check:hover { background: var(--gray-50); }
  .exp-check input[type=checkbox] { width: 14px; height: 14px; cursor: pointer; }
  .modal-actions { display: flex; gap: 10px; justify-content: flex-end; margin-top: 20px; }
  .btn { padding: 9px 20px; border-radius: var(--radius-sm); border: none; font-size: 13.5px; font-weight: 600; cursor: pointer; transition: all 0.15s; }
  .btn-primary { background: var(--blue); color: #fff; }
  .btn-primary:hover { background: #1348b8; }
  .btn-secondary { background: var(--gray-100); color: var(--gray-700); }
  .btn-secondary:hover { background: var(--gray-200); }

  /* PRINT */
  @media print {
    .sidebar, .app-header, .top-controls, .course-select-wrap, .cat-row, .search-bar, .add-btn, .modal-overlay { display: none !important; }
    .app-body { grid-template-columns: 1fr; }
    .main { padding: 0; }
    .exp-card { break-inside: avoid; }
  }

  /* EXPORT BTN */
  .export-btn { padding: 8px 16px; border-radius: var(--radius-sm); border: 1.5px solid var(--gray-200); background: #fff; font-size: 13px; font-weight: 600; cursor: pointer; color: var(--gray-700); transition: all 0.15s; display: flex; align-items: center; gap: 6px; }
  .export-btn:hover { border-color: var(--blue); color: var(--blue); }
  .welcome { display: flex; flex-direction: column; align-items: center; justify-content: center; height: 100%; text-align: center; padding: 40px; }
  .welcome h2 { font-size: 22px; font-weight: 700; color: var(--gray-700); margin-bottom: 10px; }
  .welcome p { color: var(--gray-500); font-size: 14px; max-width: 360px; }
  .welcome-icon { font-size: 64px; margin-bottom: 20px; }
  @media (max-width: 760px) { .top-controls { grid-template-columns: 1fr; } .top-controls .add-btn { width: 100%; } .custom-exp-grid { grid-template-columns: 1fr; } }
  .note-banner { background: #fef9c3; border: 1px solid #fde047; border-radius: var(--radius-sm); padding: 10px 14px; font-size: 12.5px; color: #713f12; margin-bottom: 16px; display: flex; gap: 8px; align-items: flex-start; }


  /* PRAXILABS DARK BRAND THEME */
  :root {
    --bg: #030814;
    --panel: rgba(8, 15, 31, 0.86);
    --panel-2: rgba(12, 22, 43, 0.92);
    --border: rgba(120, 143, 184, 0.24);
    --text: #f8fbff;
    --muted: #aab6cc;
    --cyan: #11d9d0;
    --blue: #3288ff;
    --pink: #ff4f76;
    --violet: #9b6bff;
    --orange: #ff9d2e;
    --green: #19e6a4;
    --radius: 16px;
    --radius-sm: 10px;
    --shadow: 0 12px 40px rgba(0,0,0,0.34);
    --shadow-md: 0 18px 55px rgba(0,0,0,0.45);
  }
  body {
    font-family: Inter, 'Segoe UI', Tahoma, Arial, sans-serif;
    background:
      radial-gradient(circle at 10% 0%, rgba(17,217,208,0.14), transparent 28%),
      radial-gradient(circle at 90% 10%, rgba(255,79,118,0.16), transparent 28%),
      linear-gradient(135deg, #030712 0%, #071122 52%, #030814 100%);
    color: var(--text);
  }
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    pointer-events: none;
    opacity: .14;
    background-image:
      linear-gradient(rgba(255,255,255,.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(255,255,255,.04) 1px, transparent 1px);
    background-size: 48px 48px;
  }
  .app-header {
    position: relative;
    display: grid;
    grid-template-columns: 1fr auto;
    gap: 18px;
    align-items: center;
    padding: 28px 34px 22px;
    background: transparent;
    border-bottom: 1px solid var(--border);
  }
  .brand-block { display:flex; align-items:center; gap:18px; min-width:0; }
  .brand-logo { width: 210px; max-width: 44vw; height:auto; object-fit:contain; filter: drop-shadow(0 18px 34px rgba(17,217,208,.18)); }
  .brand-copy h1 { font-size: 25px; line-height:1.15; margin:0 0 6px; font-weight:800; color:#fff; letter-spacing:-.02em; }
  .brand-copy p { color: var(--muted); font-size:14px; opacity:1; }
  .header-actions { display:flex; align-items:center; justify-content:flex-end; }
  .lang-control {
    display:flex; align-items:center; gap:10px; padding: 8px 12px;
    border: 1px solid transparent;
    background: linear-gradient(#071122,#071122) padding-box, linear-gradient(100deg,var(--pink),var(--cyan)) border-box;
    border-radius: 12px; box-shadow: var(--shadow); color:#fff;
  }
  .language-dropdown { width:auto; min-width: 150px; padding: 8px 28px 8px 4px; border:0; background:transparent; color:#fff; box-shadow:none; font-weight:600; }
  .language-dropdown option { background:#071122; color:#fff; }
  .language-dropdown:focus { outline: none; border:0; }
  .header-meta { grid-column: 1 / -1; margin-top: 4px; gap: 10px; }
  .header-badge {
    background: rgba(255,255,255,0.05); border:1px solid var(--border); color: var(--muted);
    padding: 7px 12px; border-radius: 999px;
  }
  .app-body { padding: 22px 28px 30px; display:grid; grid-template-columns:1fr; gap:16px; min-height:auto; }
  .top-controls {
    display:grid; grid-template-columns: minmax(260px, 480px) auto; align-items:end; gap:14px;
    background: var(--panel); border:1px solid var(--border); border-radius: var(--radius); padding:18px; box-shadow:var(--shadow); backdrop-filter: blur(16px);
  }
  .faculty-select-wrap label, .course-select-wrap label, .form-group label, .cat-label { color: #f27ad9; text-transform: uppercase; letter-spacing:.06em; font-size:12px; }
  .faculty-dropdown, .course-dropdown, .form-group input, .form-group select, .search-bar {
    background: rgba(3,8,20,.78); border:1px solid var(--border); color:#fff; box-shadow:none;
  }
  .faculty-dropdown option, .course-dropdown option, .form-group select option { background:#071122; color:#fff; }
  .faculty-dropdown:focus, .course-dropdown:focus, .form-group input:focus, .form-group select:focus, .search-bar:focus-within { border-color: var(--cyan); }
  .add-btn, .export-btn, .btn {
    border:1px solid transparent; background: linear-gradient(#0a1528,#0a1528) padding-box, linear-gradient(100deg,var(--pink),var(--cyan)) border-box;
    color:#fff; box-shadow:none; border-radius:12px;
  }
  .add-btn:hover, .export-btn:hover, .btn:hover { transform: translateY(-1px); color:#fff; box-shadow: 0 10px 28px rgba(17,217,208,.14); }
  .main { padding:0; }
  .welcome, .course-header, .stats-row, .course-select-wrap, .search-bar, .cat-row, .note-banner, .exp-grid, .modal {
    position: relative;
  }
  .welcome, .content-panel, .course-header-wrap, .filter-panel, .experiments-panel {
    background: var(--panel); border:1px solid var(--border); border-radius: var(--radius); box-shadow: var(--shadow); backdrop-filter: blur(16px);
  }
  .welcome { min-height: 360px; color:#fff; }
  .welcome h2, .course-title { color:#fff; }
  .welcome p, .course-subtitle, .stat-lbl, .exp-cat-tag, .exp-dur { color:var(--muted); }
  .course-header { background: var(--panel); border:1px solid var(--border); border-radius:var(--radius); padding:24px 28px; box-shadow:var(--shadow); }
  .stats-row { grid-template-columns: repeat(4, minmax(150px,1fr)); }
  .stat-card {
    background: linear-gradient(145deg, rgba(9,22,49,.92), rgba(7,13,28,.92));
    border:1px solid var(--border); color:#fff; box-shadow:none; position:relative; overflow:hidden;
  }
  .stat-card::after { content:''; position:absolute; inset:0; background: linear-gradient(120deg, rgba(255,79,118,.08), rgba(17,217,208,.06)); pointer-events:none; }
  .stat-val { color:#fff; }
  .course-select-wrap, .filter-panel { background: var(--panel); border:1px solid var(--border); border-radius:var(--radius); padding:18px; box-shadow:var(--shadow); }
  .search-bar { padding: 12px 14px; }
  .search-bar input { color:#fff; }
  .search-bar input::placeholder, .form-group input::placeholder { color:#71809b; }
  .cat-row { background: var(--panel); border:1px solid var(--border); border-radius:var(--radius); padding:14px 18px; }
  .cat-pill { background:rgba(3,8,20,.78); color:#dce7ff; border:1px solid var(--border); padding:7px 13px; }
  .cat-pill:hover { border-color:var(--cyan); color:#fff; }
  .cat-pill.cat-all.active { background:linear-gradient(100deg,var(--pink),var(--blue)); border-color:transparent; }
  .cat-pill.cat-bio.active { background:rgba(25,230,164,.13); border-color:var(--green); color:#9dffd8; }
  .cat-pill.cat-chem.active { background:rgba(50,136,255,.16); border-color:var(--blue); color:#9ecbff; }
  .cat-pill.cat-phys.active { background:rgba(255,79,118,.14); border-color:var(--pink); color:#ffb4c3; }
  .note-banner { background:rgba(255,157,46,.10); border:1px solid rgba(255,157,46,.35); color:#ffd69d; }
  .exp-grid { display:grid; grid-template-columns: repeat(2, minmax(0,1fr)); gap:12px; }
  .exp-card {
    background: rgba(6,14,30,.84); border:1px solid var(--border); color:#fff; box-shadow:none;
    display:grid; grid-template-columns:auto 1fr; gap:12px; align-items:start; padding:14px;
  }
  .exp-card:hover { border-color: rgba(17,217,208,.65); box-shadow: 0 12px 34px rgba(17,217,208,.08); }
  .exp-icon-tile { width:42px; height:42px; border-radius:12px; display:flex; align-items:center; justify-content:center; border:1px solid var(--border); background:rgba(255,255,255,.04); color:var(--cyan); }
  .exp-name { color:#fff; font-size:14px; }
  .exp-footer { grid-column:2; flex-wrap:wrap; justify-content:flex-start; }
  .branch-badge { border:1px solid; background:transparent; }
  .badge-bio { color:#9dffd8; border-color:rgba(25,230,164,.65); background:rgba(25,230,164,.08); }
  .badge-chem { color:#9ecbff; border-color:rgba(50,136,255,.7); background:rgba(50,136,255,.10); }
  .badge-phys { color:#ffb4c3; border-color:rgba(255,79,118,.7); background:rgba(255,79,118,.10); }
  .modal-overlay { background: rgba(0,0,0,.72); backdrop-filter: blur(7px); }
  .modal { background:#071122; border:1px solid var(--border); color:#fff; box-shadow:0 24px 70px rgba(0,0,0,.55); }
  .modal p { color:var(--muted); }
  .custom-exp-box { background:rgba(255,255,255,.035); border-color:var(--border); }
  .exp-checkboxes { background:rgba(3,8,20,.55); border-color:var(--border); }
  .exp-check:hover { background:rgba(255,255,255,.05); }
  .inline-icon svg, .stat-icon svg, .exp-icon-tile svg { width:20px; height:20px; stroke:currentColor; fill:none; stroke-width:2; stroke-linecap:round; stroke-linejoin:round; }
  .inline-icon { display:inline-flex; align-items:center; justify-content:center; color:var(--cyan); }
  .stat-icon { color:var(--cyan); margin-bottom:8px; display:inline-flex; }
  .title-with-icon { display:flex; align-items:center; gap:10px; }
  @media (max-width: 900px) { .app-header { grid-template-columns:1fr; } .header-actions{justify-content:flex-start;} .stats-row,.exp-grid,.top-controls{grid-template-columns:1fr;} .brand-logo{width:170px;} }
  @media print { body { background:#fff; color:#000; } .top-controls, .header-actions { display:none!important; } }

</style>
</head>
<body>

<div class="app-header">
  <div class="brand-block">
    <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAlgAAAI4CAYAAAC2kpeGAAAABGdBTUEAALGPC/xhBQAAACBjSFJNAAB6JgAAgIQAAPoAAACA6AAAdTAAAOpgAAA6mAAAF3CculE8AAAAimVYSWZNTQAqAAAACAAFARIAAwAAAAEAAQAAARoABQAAAAEAAABKARsABQAAAAEAAABSATEAAgAAABEAAABah2kABAAAAAEAAABsAAAAAAAAASwAAAABAAABLAAAAAFBZG9iZSBJbWFnZVJlYWR5AAAAAqACAAQAAAABAAACWKADAAQAAAABAAACOAAAAADfpLoJAAAACXBIWXMAAC4jAAAuIwF4pT92AAABy2lUWHRYTUw6Y29tLmFkb2JlLnhtcAAAAAAAPHg6eG1wbWV0YSB4bWxuczp4PSJhZG9iZTpuczptZXRhLyIgeDp4bXB0az0iWE1QIENvcmUgNi4wLjAiPgogICA8cmRmOlJERiB4bWxuczpyZGY9Imh0dHA6Ly93d3cudzMub3JnLzE5OTkvMDIvMjItcmRmLXN5bnRheC1ucyMiPgogICAgICA8cmRmOkRlc2NyaXB0aW9uIHJkZjphYm91dD0iIgogICAgICAgICAgICB4bWxuczp0aWZmPSJodHRwOi8vbnMuYWRvYmUuY29tL3RpZmYvMS4wLyIKICAgICAgICAgICAgeG1sbnM6eG1wPSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvIj4KICAgICAgICAgPHRpZmY6T3JpZW50YXRpb24+MTwvdGlmZjpPcmllbnRhdGlvbj4KICAgICAgICAgPHhtcDpDcmVhdG9yVG9vbD5BZG9iZSBJbWFnZVJlYWR5PC94bXA6Q3JlYXRvclRvb2w+CiAgICAgIDwvcmRmOkRlc2NyaXB0aW9uPgogICA8L3JkZjpSREY+CjwveDp4bXBtZXRhPgpRV3oSAABAAElEQVR4Aey9CZhkR3klem8uVV3dXS2BPwESIKEFBOjZw9DyYOB9pjS2hw8hsGdMt7Efg7FnkDA2FtvTAgOULBax2MJgMJKH8RjwMt0SGLqRh7WLASzAXWDzPYHYZDYLs0rdtVdm3vvO+Ze4kVnVmxZQl/7ozoyIf4uIc6syTsWNjFsUkQKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQCAQCgUAgEAgEAoFAIBAIBAKBQCAQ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gCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgIAoKAICAICAKCgCAgCAgCgoAgIAgMIgL/H5q7dib4s3RQAAAAAElFTkSuQmCC" alt="PraxiLabs" class="brand-logo">
    <div class="brand-copy">
      <h1 id="appTitle">Virtual Experiments Mapping Guide</h1>
      <p id="appSubtitle">Quick mapping of PraxiLabs experiments to faculties, courses, and school subjects</p>
    </div>
  </div>
  <div class="header-actions">
    <label class="lang-control" for="langDropdown">
      <span class="inline-icon" id="langIconSlot"></span>
      <select id="langDropdown" class="language-dropdown" onchange="changeLanguage(this.value)" aria-label="Language">
        <option value="en">English</option>
        <option value="ar">العربية</option>
        <option value="fr">Français</option>
        <option value="es">Español</option>
        <option value="de">Deutsch</option>
      </select>
    </label>
  </div>
  <div class="header-meta">
    <span class="header-badge" id="totalExpsHeader">Loading...</span>
    <span class="header-badge" id="programsBadge">12 faculties/programs</span>
    <span class="header-badge" id="subjectsBadge">Chemistry • Biology • Physics</span>
  </div>
</div>

<div class="app-body">
  <!-- TOP CONTROLS -->
  <div class="top-controls">
    <div class="faculty-select-wrap">
      <label for="facultyDropdown" id="facultyLabel">Select faculty / stage</label>
      <select id="facultyDropdown" class="faculty-dropdown" onchange="selectFac(this.value)">
        <option value="">-- Select from list --</option>
      </select>
    </div>
    <button class="add-btn" id="addTopBtn" onclick="openAddModal()"><span class="inline-icon" data-icon="plus"></span><span>Add faculty / course / experiment</span></button>
  </div>

  <!-- MAIN -->
  <div class="main" id="mainArea">
    <div class="welcome">
      <div class="welcome-icon inline-icon"><svg viewBox="0 0 24 24"><path d="M22 9 12 4 2 9l10 5 10-5z"></path><path d="M6 11v5c0 1.7 2.7 3 6 3s6-1.3 6-3v-5"></path></svg></div>
      <h2 id="welcomeTitle">اختر كلية من القائمة</h2>
      <p id="welcomeText">اختر كلية أو مرحلة دراسية من القائمة بالأعلى لعرض التجارب والكورسات المناسبة</p>
    </div>
  </div>
</div>

<!-- MODAL -->
<div class="modal-overlay" id="addModal">
  <div class="modal">
    <h2 id="modalTitle">➕ إضافة كلية / كورس / تجربة</h2>
    <p id="modalDesc">أضف كلية أو كورس، واختر تجارب موجودة أو أضف تجربة جديدة حتى لو غير متاحة حالياً في PraxiLabs.</p>
    <div class="form-group">
      <label id="newFacLabel">اسم الكلية / البرنامج / المرحلة</label>
      <input type="text" id="newFacName" placeholder="مثال: كلية الصيدلة - جامعة القاهرة">
    </div>
    <div class="form-group">
      <label id="newCourseLabel">اسم الكورس / المادة</label>
      <input type="text" id="newCrseName" placeholder="مثال: بيوكيمياء 1">
    </div>

    <div class="custom-exp-box">
      <div class="form-group">
        <label id="customExpLabel">إضافة تجربة جديدة غير موجودة في PraxiLabs حالياً</label>
        <input type="text" id="customExpName" placeholder="مثال: تجربة قياس pH للتربة">
      </div>
      <div class="custom-exp-grid">
        <div class="form-group">
          <label id="customBranchLabel">الفرع</label>
          <select id="customExpBranch">
            <option value="Biology">Biology</option>
            <option value="Chemistry">Chemistry</option>
            <option value="Physics">Physics</option>
            <option value="Custom">Custom</option>
          </select>
        </div>
        <div class="form-group">
          <label id="customCatLabel">التصنيف</label>
          <input type="text" id="customExpCat" placeholder="مثال: Biochemistry">
        </div>
      </div>
      <div class="form-group" style="margin-top:10px;margin-bottom:0">
        <label id="customDurLabel">المدة بالدقائق</label>
        <input type="number" id="customExpDur" min="0" value="10">
      </div>
    </div>

    <div class="form-group">
      <label id="chooseExpLabel">أو اختر تجارب موجودة</label>
      <div class="exp-checkboxes" id="expCheckboxes"></div>
    </div>
    <div class="modal-actions">
      <button class="btn btn-secondary" id="cancelBtn" onclick="closeModal()">إلغاء</button>
      <button class="btn btn-primary" id="saveBtn" onclick="saveNewCourse()">حفظ</button>
    </div>
  </div>
</div>

<script>
// ===========================
// DATA
// ===========================
const EXPS = {
  // BIOLOGY
  "2D Protein Electrophoresis": {b:"Biology", c:"Molecular Biology", d:33},
  "Affinity Chromatography and HPLC": {b:"Biology", c:"Biochemistry", d:19},
  "Agarose Gel Electrophoresis of DNA": {b:"Biology", c:"Molecular Biology", d:13},
  "Amylase Test": {b:"Biology", c:"Physiology", d:53},
  "Antibiotic Sensitivity Test (Disc Diffusion Method)": {b:"Biology", c:"Microbiology", d:5},
  "Bacterial Plating Out Technique (Streak Plate Method)": {b:"Biology", c:"Microbiology", d:8},
  "Blood Grouping": {b:"Biology", c:"Physiology", d:10},
  "Blood Serum Extraction": {b:"Biology", c:"Physiology", d:15},
  "Building a Model for Catalytic Interactions": {b:"Biology", c:"Biochemistry", d:8},
  "Catalase Test": {b:"Biology", c:"Microbiology", d:2},
  "cDNA Synthesis": {b:"Biology", c:"Molecular Biology", d:11},
  "Cell Culture": {b:"Biology", c:"Cell Biology", d:26},
  "Citrate Test": {b:"Biology", c:"Microbiology", d:16},
  "Cloning - Blue and White Screening": {b:"Biology", c:"Molecular Biology", d:2},
  "Cloning - DNA Agarose Gel Electrophoresis of Digested Plasmid": {b:"Biology", c:"Molecular Biology", d:11},
  "Cloning - DNA Isolation and Restriction Digestion": {b:"Biology", c:"Molecular Biology", d:25},
  "Cloning - Growth and Isolation of Plasmid DNA (Alkaline Lysis)": {b:"Biology", c:"Molecular Biology", d:18},
  "Cloning - Isolation of Sequencing Grade Plasmid": {b:"Biology", c:"Molecular Biology", d:10},
  "Cloning - Transformation": {b:"Biology", c:"Molecular Biology", d:20},
  "Coagulase Test": {b:"Biology", c:"Microbiology", d:6},
  "Competent Cells Preparation": {b:"Biology", c:"Microbiology", d:15},
  "Cultivation and Preparation of the Virus in Chick Embryo": {b:"Biology", c:"Microbiology", d:5},
  "DNA Extraction": {b:"Biology", c:"Molecular Biology", d:16},
  "DNA Fingerprinting Using Gel Electrophoresis": {b:"Biology", c:"Molecular Biology", d:24},
  "DNA Microarray": {b:"Biology", c:"Molecular Biology", d:40},
  "DNA Sequencing": {b:"Biology", c:"Molecular Biology", d:44},
  "ELISA Sandwich": {b:"Biology", c:"Immunology", d:11},
  "Elispot Assay (Dot ELISA)": {b:"Biology", c:"Immunology", d:34},
  "Erythrocyte Sedimentation Rate (ESR)": {b:"Biology", c:"Physiology", d:10},
  "Flow Cytometry": {b:"Biology", c:"Immunology", d:14},
  "Genetic Transformation in Competent Cells": {b:"Biology", c:"Molecular Biology", d:20},
  "Gram Stain": {b:"Biology", c:"Microbiology", d:5},
  "Haemagglutination Tests": {b:"Biology", c:"Microbiology", d:6},
  "Immunofluorescence Assay": {b:"Biology", c:"Immunology", d:12},
  "In Vitro 8-OHdG DNA Adduct Assay": {b:"Biology", c:"Toxicology", d:48},
  "In Vitro Acid Phosphatase Assay": {b:"Biology", c:"Toxicology", d:39},
  "In Vitro Annexin V / PI Uptake Assay": {b:"Biology", c:"Toxicology", d:33},
  "In Vitro BrdU Assay": {b:"Biology", c:"Toxicology", d:48},
  "In Vitro Caspase 3/7 Assay": {b:"Biology", c:"Toxicology", d:40},
  "In Vitro Cell Viability - Alamar Blue": {b:"Biology", c:"Toxicology", d:35},
  "In Vitro Cell Viability - LDH Assay": {b:"Biology", c:"Toxicology", d:37},
  "In Vitro Chromosomal Aberration Test": {b:"Biology", c:"Toxicology", d:72},
  "In Vitro COMET Assay (SCGE)": {b:"Biology", c:"Toxicology", d:52},
  "In Vitro Cytokinesis-Block Micronucleus Assay": {b:"Biology", c:"Toxicology", d:70},
  "In Vitro FDA/PI Staining Assay": {b:"Biology", c:"Toxicology", d:35},
  "In Vitro Histone H2AX Phosphorylation Assay": {b:"Biology", c:"Toxicology", d:39},
  "In Vitro Neutral Red Uptake Assay": {b:"Biology", c:"Toxicology", d:33},
  "Indole Test": {b:"Biology", c:"Microbiology", d:4},
  "Microbial Count and Enumeration": {b:"Biology", c:"Microbiology", d:15},
  "Microbial Isolation": {b:"Biology", c:"Microbiology", d:10},
  "Mitosis in Onion Roots": {b:"Biology", c:"Molecular Biology", d:20},
  "Motility Test (Hanging Drop)": {b:"Biology", c:"Microbiology", d:10},
  "Motility Test (Semi-Solid Agar)": {b:"Biology", c:"Microbiology", d:10},
  "Motility Test (Wet Mount)": {b:"Biology", c:"Microbiology", d:10},
  "Oxidase Test": {b:"Biology", c:"Microbiology", d:1},
  "PCR Conventional": {b:"Biology", c:"Molecular Biology", d:10},
  "Polarographic Oxygen Respirometry (Bioenergetics)": {b:"Biology", c:"Bioenergetics", d:10},
  "Preparation of Washed Red Blood Cells": {b:"Biology", c:"Physiology", d:6},
  "Production of Monoclonal Antibodies": {b:"Biology", c:"Immunology", d:91},
  "Protein Electrophoresis": {b:"Biology", c:"Molecular Biology", d:15},
  "Real Time PCR": {b:"Biology", c:"Molecular Biology", d:8},
  "Red Blood Cell Count": {b:"Biology", c:"Physiology", d:5},
  "RNA Extraction": {b:"Biology", c:"Molecular Biology", d:8},
  "Safety Lab": {b:"Biology", c:"General", d:8},
  "Spread Plate Technique": {b:"Biology", c:"Microbiology", d:9},
  "Total Protein Estimation (Bradford)": {b:"Biology", c:"Biochemistry", d:12},
  "Triple Sugar Iron Test": {b:"Biology", c:"Microbiology", d:15},
  "Urease Test": {b:"Biology", c:"Microbiology", d:4},
  "Western Blot": {b:"Biology", c:"Molecular Biology", d:21},
  "White Blood Cell Count (WBCs)": {b:"Biology", c:"Physiology", d:10},
  "Widal Test": {b:"Biology", c:"Microbiology", d:15},
  "XTT Viability Assay": {b:"Biology", c:"Toxicology", d:27},
  "Ziehl-Neelsen Staining Technique": {b:"Biology", c:"Microbiology", d:5},
  // Biochem extras
  "Biuret Test (Protein Scheme)": {b:"Biology", c:"Biochemistry", d:15},
  "Benedict's Test": {b:"Biology", c:"Biochemistry", d:10},
  "Heat Coagulation Test": {b:"Biology", c:"Biochemistry", d:10},
  "Heller's Test": {b:"Biology", c:"Biochemistry", d:10},
  "Blood Grouping ABO": {b:"Biology", c:"Physiology", d:10},

  // CHEMISTRY
  "Analysis of NaOH and Na2CO3 Mixture (Warder Titration)": {b:"Chemistry", c:"Analytical Chemistry", d:54},
  "Aspirin Titration (Weak Acid / Strong Base)": {b:"Chemistry", c:"Analytical Chemistry", d:18},
  "Determination of Acetic Acid Concentration": {b:"Chemistry", c:"Analytical Chemistry", d:46},
  "Determination of Chlorides in Water (Volhard's Method)": {b:"Chemistry", c:"Analytical Chemistry", d:19},
  "Determination of Citric Acid in Soda": {b:"Chemistry", c:"Analytical Chemistry", d:15},
  "Determination of Silver Nitrate by Fajan's Method": {b:"Chemistry", c:"Analytical Chemistry", d:22},
  "Determination of Silver Nitrate by Mohr's Method": {b:"Chemistry", c:"Analytical Chemistry", d:28},
  "Determination of Sulphuric Acid Concentration": {b:"Chemistry", c:"Analytical Chemistry", d:16},
  "Determination of Water Hardness (Complexometric Titration)": {b:"Chemistry", c:"Analytical Chemistry", d:25},
  "Determining Molarity of HCl by Standard Na2CO3": {b:"Chemistry", c:"Analytical Chemistry", d:26},
  "Determining Molarity of NaOH by Standard HCl": {b:"Chemistry", c:"Analytical Chemistry", d:53},
  "Determining Percent of Citric Acid in Apple Juice": {b:"Chemistry", c:"Analytical Chemistry", d:15},
  "Flame Test": {b:"Chemistry", c:"Inorganic Chemistry", d:9},
  "GC Mass Analysis": {b:"Chemistry", c:"Analytical Chemistry", d:7},
  "Gravimetric Analysis of Sulfate as Barium Sulfate": {b:"Chemistry", c:"Analytical Chemistry", d:13},
  "IR Analysis": {b:"Chemistry", c:"Analytical Chemistry", d:2},
  "NMR Analysis": {b:"Chemistry", c:"Analytical Chemistry", d:4},
  "Safety Lab (Chemistry)": {b:"Chemistry", c:"General Chemistry", d:8},
  "Standardization of Potassium Permanganate": {b:"Chemistry", c:"Analytical Chemistry", d:25},
  "Standardization of Sodium Thiosulphate (Iodometric)": {b:"Chemistry", c:"Analytical Chemistry", d:21},
  "Strong Acid-Strong Base Titration (HCl-NaOH)": {b:"Chemistry", c:"Analytical Chemistry", d:30},
  "Vinegar Titration": {b:"Chemistry", c:"Analytical Chemistry", d:10},
  "Weak Base / Strong Acid Titration": {b:"Chemistry", c:"Analytical Chemistry", d:33},
  "Vitamin C Analysis (REDOX)": {b:"Chemistry", c:"Analytical Chemistry", d:15},
  // Organic
  "Claisen-Schmidt Reaction (Synthesis of Dibenzalacetone)": {b:"Chemistry", c:"Organic Chemistry", d:12},
  "Diels-Alder Reaction": {b:"Chemistry", c:"Organic Chemistry", d:15},
  "Electrophilic Substitution (Azo Coupling)": {b:"Chemistry", c:"Organic Chemistry", d:15},
  "Esterification": {b:"Chemistry", c:"Organic Chemistry", d:15},
  "Friedel-Crafts Acylation of Anisole": {b:"Chemistry", c:"Organic Chemistry", d:15},
  "Grignard Preparation": {b:"Chemistry", c:"Organic Chemistry", d:30},
  "Nitration of Methylbenzoate": {b:"Chemistry", c:"Organic Chemistry", d:24},
  "Preparation of Beta Naphthyl Acetate": {b:"Chemistry", c:"Organic Chemistry", d:30},
  "Preparation of Ethyl Propionate (Fisher Esterification)": {b:"Chemistry", c:"Organic Chemistry", d:30},
  "Preparation of Paracetamol": {b:"Chemistry", c:"Organic Chemistry", d:20},
  "Reaction of Alkyl Halides (Hydrolysis of Alcohols)": {b:"Chemistry", c:"Organic Chemistry", d:19},
  "Saponification Reaction": {b:"Chemistry", c:"Organic Chemistry", d:7},
  "Synthesis of Aspirin": {b:"Chemistry", c:"Organic Chemistry", d:15},
  "Test for Amide Group": {b:"Chemistry", c:"Organic Chemistry", d:3},
  "Test for Carboxylic Acid Group (Lactic Acid)": {b:"Chemistry", c:"Organic Chemistry", d:15},
  "Tests for Aldehydic and Ketonic Groups": {b:"Chemistry", c:"Organic Chemistry", d:17},
  "Tests for Carboxylic Group": {b:"Chemistry", c:"Organic Chemistry", d:20},
  "Tests for Hydroxyl Group": {b:"Chemistry", c:"Organic Chemistry", d:2},
  "Tests for Phenolic Group": {b:"Chemistry", c:"Organic Chemistry", d:3},
  // Inorganic radicals (representative)
  "Test for Aluminum Radical": {b:"Chemistry", c:"Inorganic Chemistry", d:5},
  "Test for Ammonium Radical": {b:"Chemistry", c:"Inorganic Chemistry", d:7},
  "Test for Barium Radical": {b:"Chemistry", c:"Inorganic Chemistry", d:8},
  "Test for Bicarbonate Radical": {b:"Chemistry", c:"Inorganic Chemistry", d:7},
  "Test for Bromide Radical": {b:"Chemistry", c:"Inorganic Chemistry", d:10},
  "Test for Calcium Radical": {b:"Chemistry", c:"Inorganic Chemistry", d:7},
  "Test for Carbonate Radical": {b:"Chemistry", c:"Inorganic Chemistry", d:6},
  "Test for Chloride Radical": {b:"Chemistry", c:"Inorganic Chemistry", d:11},
  "Test for Cupric Radical": {b:"Chemistry", c:"Inorganic Chemistry", d:9},
  "Test for Ferric Radical": {b:"Chemistry", c:"Inorganic Chemistry", d:6},
  "Test for Iodide Radical": {b:"Chemistry", c:"Inorganic Chemistry", d:7},
  "Test for Magnesium Radical": {b:"Chemistry", c:"Inorganic Chemistry", d:5},
  "Test for Phosphate Radical": {b:"Chemistry", c:"Inorganic Chemistry", d:9},
  "Test for Sulphate Radical": {b:"Chemistry", c:"Inorganic Chemistry", d:8},
  "Test for Sulphide Radical": {b:"Chemistry", c:"Inorganic Chemistry", d:8},
  "Test for Zinc Radical": {b:"Chemistry", c:"Inorganic Chemistry", d:7},
  "Unknown Basic Radicals (1-18)": {b:"Chemistry", c:"Inorganic Chemistry", d:60},
  "Unknown Acidic Radicals (1-10)": {b:"Chemistry", c:"Inorganic Chemistry", d:30},
  // Pharma extras
  "Borntrager's Test": {b:"Chemistry", c:"Natural Products", d:15},
  "Extraction of Anthraquinone Glycosides": {b:"Chemistry", c:"Natural Products", d:20},

  // PHYSICS
  "Archimedes Principle": {b:"Physics", c:"Properties of Matter", d:2},
  "Ballistic Pendulum": {b:"Physics", c:"Mechanics", d:3},
  "Band Gap Energy of Semiconductors": {b:"Physics", c:"Modern Physics", d:6},
  "Black Body Radiation and Stefan-Boltzmann Law": {b:"Physics", c:"Modern Physics", d:6},
  "Boyle's Law": {b:"Physics", c:"Thermodynamics", d:2},
  "Characteristics of Solar Cell (I)": {b:"Physics", c:"Modern Physics", d:5},
  "Characteristics of Solar Cell (II)": {b:"Physics", c:"Modern Physics", d:6},
  "Characteristics of Solar Cell (III)": {b:"Physics", c:"Modern Physics", d:11},
  "Convex Lens": {b:"Physics", c:"Optics", d:5},
  "Density Measurement": {b:"Physics", c:"Properties of Matter", d:5},
  "Determination of Coefficient of Viscosity (Stokes' Law)": {b:"Physics", c:"Properties of Matter", d:5},
  "Determination of Unknown Capacitance and Inductance (AC Circuits)": {b:"Physics", c:"Electromagnetism", d:15},
  "Electrostatic Demonstration": {b:"Physics", c:"Electricity", d:17},
  "Faraday's Law": {b:"Physics", c:"Electricity", d:5},
  "Forced Oscillations": {b:"Physics", c:"Waves", d:15},
  "Franck-Hertz Experiment (Neon Tube)": {b:"Physics", c:"Modern Physics", d:20},
  "Free Fall": {b:"Physics", c:"Mechanics", d:5},
  "Hooke's Law": {b:"Physics", c:"Waves", d:4},
  "Joule's Experiment": {b:"Physics", c:"Thermodynamics", d:8},
  "Kirchhoff's Loop Rule": {b:"Physics", c:"Electricity", d:2},
  "Lami's Rule": {b:"Physics", c:"Mechanics", d:6},
  "Laser Beam Divergence": {b:"Physics", c:"Modern Physics", d:3},
  "Linear Motion": {b:"Physics", c:"Mechanics", d:5},
  "Magnetic Field of Circular Loop Current": {b:"Physics", c:"Electromagnetism", d:4},
  "Magnetic Force on a Wire": {b:"Physics", c:"Electromagnetism", d:30},
  "Magnetic Moment of a Bar Magnet": {b:"Physics", c:"Electromagnetism", d:2},
  "Michelson's Interferometer": {b:"Physics", c:"Modern Physics", d:2},
  "Millikan Oil Drop": {b:"Physics", c:"Modern Physics", d:5},
  "Motion on Inclined Surfaces": {b:"Physics", c:"Mechanics", d:2},
  "Newton's Second Law": {b:"Physics", c:"Mechanics", d:6},
  "Ohm's Law": {b:"Physics", c:"Electricity", d:30},
  "Optics Lab": {b:"Physics", c:"Optics", d:5},
  "Photoelectric Effect": {b:"Physics", c:"Modern Physics", d:20},
  "RC Circuit (Charging Capacitor)": {b:"Physics", c:"Electricity", d:4},
  "RC Circuit (Discharging Capacitor)": {b:"Physics", c:"Electricity", d:4},
  "Resonance": {b:"Physics", c:"Waves", d:5},
  "Simple Pendulum": {b:"Physics", c:"Waves", d:5},
  "Specific Heat of Solids": {b:"Physics", c:"Thermodynamics", d:5},
  "Speed of Sound (Closed Columns)": {b:"Physics", c:"Waves", d:3},
  "Speed of Sound (Open Columns)": {b:"Physics", c:"Waves", d:4},
  "Static Friction Coefficient": {b:"Physics", c:"Mechanics", d:10},
  "Study of I-V Characteristics (Non-Ohmic Resistance)": {b:"Physics", c:"Electricity", d:5},
  "Temperature Coefficient of Resistance": {b:"Physics", c:"Electromagnetism", d:2},
  "Variation of Thermistor Resistance with Temperature": {b:"Physics", c:"Electricity", d:3},
  "Young's Modulus for Metallic Rod": {b:"Physics", c:"Properties of Matter", d:3},
  "Zeeman Effect": {b:"Physics", c:"Modern Physics", d:4},
};

const FACULTIES = [
  {
    id:"pharma", name:"كلية الصيدلة", icon:"💊", color:"#e8f0fe",
    courses: {
      "كيمياء تحليلية دوائية / Pharmaceutical Analytical Chemistry": ["Strong Acid-Strong Base Titration (HCl-NaOH)","Aspirin Titration (Weak Acid / Strong Base)","Determination of Acetic Acid Concentration","Determination of Citric Acid in Soda","Determining Molarity of NaOH by Standard HCl","Determining Molarity of HCl by Standard Na2CO3","Standardization of Potassium Permanganate","Standardization of Sodium Thiosulphate (Iodometric)","Gravimetric Analysis of Sulfate as Barium Sulfate","Determination of Water Hardness (Complexometric Titration)","Determination of Sulphuric Acid Concentration","Vinegar Titration","Weak Base / Strong Acid Titration","Determination of Chlorides in Water (Volhard's Method)","Vitamin C Analysis (REDOX)","Determining Percent of Citric Acid in Apple Juice","GC Mass Analysis","IR Analysis","NMR Analysis"],
      "كيمياء عضوية دوائية / Pharmaceutical Organic Chemistry": ["Synthesis of Aspirin","Preparation of Paracetamol","Esterification","Saponification Reaction","Grignard Preparation","Preparation of Ethyl Propionate (Fisher Esterification)","Preparation of Beta Naphthyl Acetate","Friedel-Crafts Acylation of Anisole","Electrophilic Substitution (Azo Coupling)","Diels-Alder Reaction","Claisen-Schmidt Reaction (Synthesis of Dibenzalacetone)","Nitration of Methylbenzoate","Reaction of Alkyl Halides (Hydrolysis of Alcohols)","Test for Amide Group","Tests for Hydroxyl Group","Tests for Phenolic Group","Tests for Aldehydic and Ketonic Groups","Tests for Carboxylic Group","Test for Carboxylic Acid Group (Lactic Acid)"],
      "كيمياء لاعضوية وفيزيائية / Inorganic & Physical Chemistry": ["Flame Test","Test for Aluminum Radical","Test for Ammonium Radical","Test for Barium Radical","Test for Calcium Radical","Test for Chloride Radical","Test for Sulphate Radical","Unknown Basic Radicals (1-18)","Unknown Acidic Radicals (1-10)","Safety Lab (Chemistry)"],
      "بيوكيمياء / Biochemistry": ["Amylase Test","Total Protein Estimation (Bradford)","Biuret Test (Protein Scheme)","Heat Coagulation Test","Heller's Test","Benedict's Test","Affinity Chromatography and HPLC","Building a Model for Catalytic Interactions","Polarographic Oxygen Respirometry (Bioenergetics)"],
      "بيولوجيا خلوية / Cell Biology": ["Cell Culture","DNA Extraction","RNA Extraction","Mitosis in Onion Roots"],
      "ميكروبيولوجيا / General Microbiology": ["Gram Stain","Ziehl-Neelsen Staining Technique","Antibiotic Sensitivity Test (Disc Diffusion Method)","Bacterial Plating Out Technique (Streak Plate Method)","Catalase Test","Coagulase Test","Spread Plate Technique","Microbial Isolation"],
      "بيوكيمياء سريرية / Clinical Biochemistry": ["ELISA Sandwich","Elispot Assay (Dot ELISA)","Flow Cytometry","Immunofluorescence Assay","Production of Monoclonal Antibodies"],
      "بيوتكنولوجي / Biotechnology": ["DNA Extraction","PCR Conventional","Real Time PCR","Agarose Gel Electrophoresis of DNA","Cloning - DNA Isolation and Restriction Digestion","Cloning - Transformation","Cloning - Blue and White Screening","Cloning - Growth and Isolation of Plasmid DNA (Alkaline Lysis)","Cloning - Isolation of Sequencing Grade Plasmid","Cloning - DNA Agarose Gel Electrophoresis of Digested Plasmid","DNA Sequencing"],
      "فارماكوجنوسي / Pharmacognosy": ["NMR Analysis","Borntrager's Test","Extraction of Anthraquinone Glycosides","Vitamin C Analysis (REDOX)"],
      "دم وأنسجة / Blood & Tissues": ["Preparation of Washed Red Blood Cells","Red Blood Cell Count","White Blood Cell Count (WBCs)","Blood Grouping","Erythrocyte Sedimentation Rate (ESR)"],
    }
  },
  {
    id:"science", name:"كلية العلوم", icon:"🔭", color:"#dcfce7",
    courses: {
      "كيمياء عامة / General Chemistry (CHEM 101)": ["Flame Test","Test for Aluminum Radical","Test for Ammonium Radical","Test for Barium Radical","Test for Bicarbonate Radical","Test for Bromide Radical","Test for Calcium Radical","Test for Carbonate Radical","Test for Chloride Radical","Test for Cupric Radical","Test for Ferric Radical","Test for Iodide Radical","Test for Magnesium Radical","Test for Phosphate Radical","Test for Sulphate Radical","Test for Sulphide Radical","Test for Zinc Radical","Unknown Basic Radicals (1-18)","Unknown Acidic Radicals (1-10)","Safety Lab (Chemistry)"],
      "كيمياء عضوية / Organic Chemistry (CHEM 211/215)": ["Esterification","Synthesis of Aspirin","Diels-Alder Reaction","Nitration of Methylbenzoate","Claisen-Schmidt Reaction (Synthesis of Dibenzalacetone)","Electrophilic Substitution (Azo Coupling)","Tests for Hydroxyl Group","Tests for Phenolic Group","Test for Carboxylic Acid Group (Lactic Acid)","Reaction of Alkyl Halides (Hydrolysis of Alcohols)","Grignard Preparation","Friedel-Crafts Acylation of Anisole","Tests for Aldehydic and Ketonic Groups","Tests for Carboxylic Group","Test for Amide Group"],
      "كيمياء تحليلية / Analytical Chemistry (APCH 337)": ["Strong Acid-Strong Base Titration (HCl-NaOH)","Aspirin Titration (Weak Acid / Strong Base)","Determination of Acetic Acid Concentration","Determination of Citric Acid in Soda","Determining Molarity of NaOH by Standard HCl","Standardization of Potassium Permanganate","Standardization of Sodium Thiosulphate (Iodometric)","Gravimetric Analysis of Sulfate as Barium Sulfate","Determination of Water Hardness (Complexometric Titration)","Determination of Sulphuric Acid Concentration","Determining Percent of Citric Acid in Apple Juice","GC Mass Analysis","IR Analysis","NMR Analysis","Vitamin C Analysis (REDOX)"],
      "بيولوجيا جزيئية / Molecular Biology (BIOC 303/405)": ["DNA Extraction","Agarose Gel Electrophoresis of DNA","PCR Conventional","Real Time PCR","RNA Extraction","cDNA Synthesis","Protein Electrophoresis","Western Blot","Mitosis in Onion Roots"],
      "هندسة وراثية / Genetic Engineering (BIOC 403)": ["DNA Extraction","PCR Conventional","Real Time PCR","DNA Sequencing","Agarose Gel Electrophoresis of DNA","Cloning - DNA Isolation and Restriction Digestion","Cloning - Transformation","Cloning - Blue and White Screening","Cloning - Growth and Isolation of Plasmid DNA (Alkaline Lysis)","Cloning - Isolation of Sequencing Grade Plasmid","Cloning - DNA Agarose Gel Electrophoresis of Digested Plasmid","Genetic Transformation in Competent Cells"],
      "تحليل الجينوم / Genome Analysis (BIOT 409)": ["DNA Microarray","DNA Sequencing","2D Protein Electrophoresis","cDNA Synthesis","Real Time PCR","DNA Extraction"],
      "بروتيوميكس / Proteomics (BOTA 217)": ["2D Protein Electrophoresis","Protein Electrophoresis","Western Blot","Affinity Chromatography and HPLC","DNA Extraction"],
      "بيوتكنولوجيا نباتية / Plant Biotechnology (BIOT 301)": ["PCR Conventional","DNA Extraction","Agarose Gel Electrophoresis of DNA","Cloning - Transformation"],
      "تقنيات PCR / PCR Techniques (BOTA 426)": ["PCR Conventional","Real Time PCR","cDNA Synthesis","DNA Extraction","Agarose Gel Electrophoresis of DNA"],
      "ميكروبيولوجيا / Microbiology": ["Gram Stain","Spread Plate Technique","Bacterial Plating Out Technique (Streak Plate Method)","Antibiotic Sensitivity Test (Disc Diffusion Method)","Catalase Test","Indole Test","Microbial Count and Enumeration","Microbial Isolation"],
      "طفيليات / Parasitology (ZOOL 401)": ["DNA Extraction","ELISA Sandwich","Agarose Gel Electrophoresis of DNA","DNA Sequencing"],
      "إيكولوجيا مائية / Aquatic Ecology (ZOOL 419)": ["Determination of Chlorides in Water (Volhard's Method)"],
      "فيزياء عامة / General Physics (PHYS 102)": ["Free Fall","Hooke's Law","Simple Pendulum","Archimedes Principle","Newton's Second Law","Ohm's Law","Faraday's Law","Boyle's Law","Specific Heat of Solids","Convex Lens","Resonance","Photoelectric Effect","Band Gap Energy of Semiconductors","Electrostatic Demonstration"],
    }
  },
  {
    id:"medicine", name:"كلية الطب البشري", icon:"🩺", color:"#fce7f3",
    courses: {
      "فسيولوجيا / Physiology": ["Blood Serum Extraction","Red Blood Cell Count","White Blood Cell Count (WBCs)","Blood Grouping","Erythrocyte Sedimentation Rate (ESR)","Amylase Test","Haemagglutination Tests","Preparation of Washed Red Blood Cells"],
      "ميكروبيولوجيا / Microbiology (MINF-1)": ["Gram Stain","Antibiotic Sensitivity Test (Disc Diffusion Method)","Bacterial Plating Out Technique (Streak Plate Method)","Catalase Test","Coagulase Test","Citrate Test","Indole Test","Oxidase Test","Triple Sugar Iron Test","Urease Test","Widal Test","Ziehl-Neelsen Staining Technique","Cultivation and Preparation of the Virus in Chick Embryo","Microbial Count and Enumeration","Microbial Isolation","Motility Test (Hanging Drop)"],
      "بيوكيمياء / Biochemistry": ["Affinity Chromatography and HPLC","Total Protein Estimation (Bradford)","Biuret Test (Protein Scheme)","Heller's Test","Heat Coagulation Test","Building a Model for Catalytic Interactions","Benedict's Test","Amylase Test"],
      "مناعة / Immunology": ["ELISA Sandwich","Elispot Assay (Dot ELISA)","Flow Cytometry","Immunofluorescence Assay","Production of Monoclonal Antibodies"],
      "بيولوجيا جزيئية / Molecular Biology": ["DNA Extraction","PCR Conventional","Real Time PCR","Agarose Gel Electrophoresis of DNA","DNA Sequencing","Western Blot","RNA Extraction","cDNA Synthesis","DNA Fingerprinting Using Gel Electrophoresis"],
      "سُمية وأبحاث الخلية / Toxicology & Cell Research": ["Cell Culture","In Vitro Acid Phosphatase Assay","In Vitro Neutral Red Uptake Assay","In Vitro FDA/PI Staining Assay","In Vitro Caspase 3/7 Assay","In Vitro Chromosomal Aberration Test","In Vitro Cytokinesis-Block Micronucleus Assay","In Vitro Annexin V / PI Uptake Assay","In Vitro BrdU Assay","In Vitro 8-OHdG DNA Adduct Assay","In Vitro Histone H2AX Phosphorylation Assay","In Vitro COMET Assay (SCGE)","In Vitro Cell Viability - Alamar Blue","In Vitro Cell Viability - LDH Assay","XTT Viability Assay"],
    }
  },
  {
    id:"eng", name:"كلية الهندسة", icon:"⚙️", color:"#fef3c7",
    courses: {
      "فيزياء عامة / General Physics": ["Free Fall","Newton's Second Law","Ballistic Pendulum","Archimedes Principle","Static Friction Coefficient","Lami's Rule","Hooke's Law","Simple Pendulum","Boyle's Law","Specific Heat of Solids","Joule's Experiment","Ohm's Law","Faraday's Law","Kirchhoff's Loop Rule","RC Circuit (Charging Capacitor)","RC Circuit (Discharging Capacitor)","Electrostatic Demonstration","Convex Lens","Speed of Sound (Closed Columns)","Resonance","Linear Motion","Motion on Inclined Surfaces"],
      "كهرومغناطيسية / Electricity & Magnetism (PHM122)": ["Magnetic Field of Circular Loop Current","Magnetic Force on a Wire","Magnetic Moment of a Bar Magnet","Determination of Unknown Capacitance and Inductance (AC Circuits)","Temperature Coefficient of Resistance","Faraday's Law","Variation of Thermistor Resistance with Temperature"],
      "فيزياء حديثة / Modern Physics": ["Photoelectric Effect","Band Gap Energy of Semiconductors","Characteristics of Solar Cell (I)","Characteristics of Solar Cell (II)","Characteristics of Solar Cell (III)","Millikan Oil Drop","Franck-Hertz Experiment (Neon Tube)","Zeeman Effect","Black Body Radiation and Stefan-Boltzmann Law","Michelson's Interferometer"],
      "كيمياء هندسية / Engineering Chemistry (PHM141)": ["Safety Lab (Chemistry)","Flame Test","Test for Aluminum Radical","Test for Calcium Radical","Test for Chloride Radical","Test for Sulphate Radical","Unknown Basic Radicals (1-18)","Unknown Acidic Radicals (1-10)","Determination of Water Hardness (Complexometric Titration)","Saponification Reaction","Esterification","Standardization of Potassium Permanganate","Strong Acid-Strong Base Titration (HCl-NaOH)"],
    }
  },
  {
    id:"vet", name:"كلية الطب البيطري", icon:"🐾", color:"#f0fdf4",
    courses: {
      "ميكروبيولوجيا وإمنولوجي عام / General Bacteriology & Immunology": ["Gram Stain","Antibiotic Sensitivity Test (Disc Diffusion Method)","Bacterial Plating Out Technique (Streak Plate Method)","Spread Plate Technique","Catalase Test","Coagulase Test","Urease Test","Widal Test","Ziehl-Neelsen Staining Technique","Haemagglutination Tests","Cultivation and Preparation of the Virus in Chick Embryo","Microbial Count and Enumeration","Microbial Isolation","ELISA Sandwich","Elispot Assay (Dot ELISA)","Flow Cytometry","Immunofluorescence Assay"],
      "فسيولوجيا بيئية / Environmental Physiology": ["PCR Conventional","Real Time PCR","Affinity Chromatography and HPLC","ELISA Sandwich","Western Blot","2D Protein Electrophoresis","Protein Electrophoresis","Amylase Test","Blood Serum Extraction"],
      "جودة اللحوم / Meat Quality": ["PCR Conventional","Real Time PCR","DNA Extraction","Agarose Gel Electrophoresis of DNA","Affinity Chromatography and HPLC","ELISA Sandwich","Western Blot","2D Protein Electrophoresis","Protein Electrophoresis"],
      "فسيولوجيا / Physiology": ["Blood Serum Extraction","Red Blood Cell Count","White Blood Cell Count (WBCs)","Blood Grouping","Erythrocyte Sedimentation Rate (ESR)","Amylase Test"],
      "بيوكيمياء / Biochemistry - Principles": ["DNA Extraction","PCR Conventional","Total Protein Estimation (Bradford)","Biuret Test (Protein Scheme)","Affinity Chromatography and HPLC","Building a Model for Catalytic Interactions"],
      "مناعة / Immunology": ["ELISA Sandwich","Elispot Assay (Dot ELISA)","Flow Cytometry","Immunofluorescence Assay"],
      "بيولوجيا جزيئية / Molecular Biology": ["DNA Extraction","PCR Conventional","Agarose Gel Electrophoresis of DNA","Western Blot"],
    }
  },
  {
    id:"agri", name:"كلية الزراعة", icon:"🌾", color:"#fefce8",
    courses: {
      "كيمياء / Chemistry": ["Safety Lab (Chemistry)","Strong Acid-Strong Base Titration (HCl-NaOH)","Determination of Water Hardness (Complexometric Titration)","Saponification Reaction","Esterification","Flame Test","Test for Calcium Radical","Test for Magnesium Radical","Vitamin C Analysis (REDOX)","Gravimetric Analysis of Sulfate as Barium Sulfate","Standardization of Potassium Permanganate"],
      "ميكروبيولوجيا / Microbiology": ["Gram Stain","Spread Plate Technique","Bacterial Plating Out Technique (Streak Plate Method)","Antibiotic Sensitivity Test (Disc Diffusion Method)","Urease Test","Catalase Test","Microbial Count and Enumeration","Microbial Isolation"],
      "بيوكيمياء / Biochemistry": ["Affinity Chromatography and HPLC","Total Protein Estimation (Bradford)","Amylase Test","Building a Model for Catalytic Interactions","Benedict's Test","Biuret Test (Protein Scheme)"],
      "بيولوجيا جزيئية / Molecular Biology": ["DNA Extraction","PCR Conventional","Agarose Gel Electrophoresis of DNA","Real Time PCR","Cloning - DNA Isolation and Restriction Digestion","Cloning - Transformation"],
      "فيزياء / Physics": ["Archimedes Principle","Density Measurement","Boyle's Law","Newton's Second Law","Ohm's Law","Joule's Experiment"],
    }
  },
  {
    id:"cs", name:"كلية الحاسبات والمعلومات", icon:"💻", color:"#ede9fe",
    courses: {
      "فيزياء / Physics for Computing": ["Free Fall","Ohm's Law","Kirchhoff's Loop Rule","Faraday's Law","RC Circuit (Charging Capacitor)","RC Circuit (Discharging Capacitor)","Band Gap Energy of Semiconductors","Characteristics of Solar Cell (I)","Photoelectric Effect","Newton's Second Law","Study of I-V Characteristics (Non-Ohmic Resistance)","Variation of Thermistor Resistance with Temperature"],
    }
  },
  {
    id:"dental", name:"كلية طب الأسنان", icon:"🦷", color:"#f1f5f9",
    courses: {
      "بيوكيمياء / Biochemistry": ["Amylase Test","Total Protein Estimation (Bradford)","Biuret Test (Protein Scheme)","Affinity Chromatography and HPLC","Building a Model for Catalytic Interactions","Benedict's Test"],
      "ميكروبيولوجيا / Microbiology": ["Gram Stain","Antibiotic Sensitivity Test (Disc Diffusion Method)","Bacterial Plating Out Technique (Streak Plate Method)","Catalase Test","Spread Plate Technique","Microbial Isolation"],
      "فسيولوجيا / Physiology": ["Blood Serum Extraction","Red Blood Cell Count","White Blood Cell Count (WBCs)","Blood Grouping","Erythrocyte Sedimentation Rate (ESR)","Preparation of Washed Red Blood Cells"],
    }
  },
  {
    id:"pt", name:"كلية العلاج الطبيعي", icon:"🏥", color:"#fdf4ff",
    courses: {
      "بيوكيمياء / Biochemistry": ["Amylase Test","Total Protein Estimation (Bradford)","Biuret Test (Protein Scheme)","Building a Model for Catalytic Interactions","Polarographic Oxygen Respirometry (Bioenergetics)"],
      "ميكروبيولوجيا / Microbiology": ["Gram Stain","Antibiotic Sensitivity Test (Disc Diffusion Method)","Catalase Test","Spread Plate Technique","Microbial Isolation"],
      "فسيولوجيا / Physiology": ["Blood Serum Extraction","Red Blood Cell Count","White Blood Cell Count (WBCs)","Blood Grouping","Erythrocyte Sedimentation Rate (ESR)","Amylase Test"],
    }
  },
  {
    id:"nutri", name:"برنامج التغذية / Nutrition", icon:"🥗", color:"#ecfdf5",
    courses: {
      "فسيولوجيا بشرية / Human Physiology": ["Blood Serum Extraction","Red Blood Cell Count","White Blood Cell Count (WBCs)","Amylase Test","Blood Grouping","Erythrocyte Sedimentation Rate (ESR)"],
      "إمنولوجيا / Immunology": ["ELISA Sandwich","Flow Cytometry","Elispot Assay (Dot ELISA)","Immunofluorescence Assay"],
      "ميكروبيولوجيا غذائية / Food Microbiology": ["Antibiotic Sensitivity Test (Disc Diffusion Method)","Gram Stain","Spread Plate Technique","Microbial Count and Enumeration"],
      "بيوكيمياء / Biochemistry II": ["Real Time PCR","PCR Conventional","Total Protein Estimation (Bradford)","Polarographic Oxygen Respirometry (Bioenergetics)"],
      "فيسيوباثولوجيا التغذية / Nutrition Pathophysiology": ["Preparation of Washed Red Blood Cells","Elispot Assay (Dot ELISA)","Blood Serum Extraction"],
    }
  },
  {
    id:"applied", name:"كلية العلوم الطبية التطبيقية", icon:"🧬", color:"#fff7ed",
    courses: {
      "أسس البيولوجيا الجزيئية / Foundations of Molecular Biology (BMS141)": ["DNA Extraction","Agarose Gel Electrophoresis of DNA","PCR Conventional","Real Time PCR","RNA Extraction","cDNA Synthesis","Mitosis in Onion Roots"],
      "أسس المناعة / Foundations of Immunology (BMS172)": ["ELISA Sandwich","Immunofluorescence Assay","Flow Cytometry","Elispot Assay (Dot ELISA)","Production of Monoclonal Antibodies"],
      "أسس العدوى والطفيليات / Foundations of Infections (BMS171)": ["Gram Stain","Ziehl-Neelsen Staining Technique","Antibiotic Sensitivity Test (Disc Diffusion Method)","Bacterial Plating Out Technique (Streak Plate Method)","Coagulase Test","Oxidase Test","Catalase Test","Spread Plate Technique","Microbial Isolation"],
      "زراعة الخلايا / Cell Culture (BIO423)": ["Cell Culture","DNA Extraction","RNA Extraction","In Vitro Cell Viability - Alamar Blue","In Vitro Cell Viability - LDH Assay"],
      "DNA المُؤتلف / Recombinant DNA (BIO421)": ["Cloning - DNA Isolation and Restriction Digestion","Cloning - Transformation","Cloning - Blue and White Screening","Cloning - Growth and Isolation of Plasmid DNA (Alkaline Lysis)","Cloning - Isolation of Sequencing Grade Plasmid","Cloning - DNA Agarose Gel Electrophoresis of Digested Plasmid","DNA Sequencing","PCR Conventional"],
      "بيوكيمياء / Biochemistry (PBC201/202)": ["Amylase Test","Total Protein Estimation (Bradford)","Biuret Test (Protein Scheme)","Polarographic Oxygen Respirometry (Bioenergetics)","Affinity Chromatography and HPLC","Building a Model for Catalytic Interactions"],
      "بيولوجيا عامة / General Biology (BIO181)": ["Safety Lab (Chemistry)","Mitosis in Onion Roots","Gram Stain","Spread Plate Technique"],
      "سلامة المعمل / Lab Safety (BIO119)": ["Safety Lab (Chemistry)"],
    }
  },
];

const SECONDARY = [
  {
    id:"sec1", name:"الصف الأول الثانوي", icon:"🎒",
    courses: {
      "كيمياء": ["Safety Lab (Chemistry)","Flame Test","Test for Calcium Radical","Test for Chloride Radical","Test for Carbonate Radical","Test for Ammonium Radical","Density Measurement","Unknown Acidic Radicals (1-10)","Unknown Basic Radicals (1-18)"],
      "أحياء": ["Gram Stain","Mitosis in Onion Roots","Safety Lab (Chemistry)","Spread Plate Technique","Catalase Test","Oxidase Test"],
      "فيزياء": ["Free Fall","Hooke's Law","Simple Pendulum","Archimedes Principle","Density Measurement","Young's Modulus for Metallic Rod","Lami's Rule","Linear Motion","Motion on Inclined Surfaces"]
    }
  },
  {
    id:"sec2", name:"الصف الثاني الثانوي", icon:"🎒",
    courses: {
      "كيمياء": ["Strong Acid-Strong Base Titration (HCl-NaOH)","Aspirin Titration (Weak Acid / Strong Base)","Esterification","Saponification Reaction","Tests for Hydroxyl Group","Tests for Phenolic Group","Tests for Aldehydic and Ketonic Groups","Tests for Carboxylic Group","Determination of Water Hardness (Complexometric Titration)","Vinegar Titration"],
      "أحياء": ["DNA Extraction","Blood Grouping","Red Blood Cell Count","White Blood Cell Count (WBCs)","Catalase Test","Indole Test","Urease Test","Amylase Test","Biuret Test (Protein Scheme)","Benedict's Test"],
      "فيزياء": ["Ohm's Law","Newton's Second Law","Boyle's Law","Specific Heat of Solids","Joule's Experiment","Faraday's Law","Static Friction Coefficient","Ballistic Pendulum","Resonance","Speed of Sound (Closed Columns)"]
    }
  },
  {
    id:"sec3", name:"الصف الثالث الثانوي", icon:"🎒",
    courses: {
      "كيمياء": ["Synthesis of Aspirin","Preparation of Paracetamol","Gravimetric Analysis of Sulfate as Barium Sulfate","Standardization of Potassium Permanganate","Standardization of Sodium Thiosulphate (Iodometric)","Determination of Sulphuric Acid Concentration","Determining Molarity of NaOH by Standard HCl","Determination of Acetic Acid Concentration","GC Mass Analysis","IR Analysis","NMR Analysis"],
      "أحياء": ["PCR Conventional","Agarose Gel Electrophoresis of DNA","DNA Extraction","Antibiotic Sensitivity Test (Disc Diffusion Method)","Amylase Test","Western Blot","Protein Electrophoresis","Real Time PCR","Gram Stain","Widal Test"],
      "فيزياء": ["Photoelectric Effect","Band Gap Energy of Semiconductors","RC Circuit (Charging Capacitor)","RC Circuit (Discharging Capacitor)","Magnetic Force on a Wire","Determination of Unknown Capacitance and Inductance (AC Circuits)","Franck-Hertz Experiment (Neon Tube)","Zeeman Effect","Black Body Radiation and Stefan-Boltzmann Law","Millikan Oil Drop"]
    }
  },
];


// ===========================
// BRAND ICONS + DISPLAY HELPERS
// ===========================
const ICONS = {
  globe:'<svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"></circle><path d="M2 12h20"></path><path d="M12 2a15.3 15.3 0 0 1 0 20"></path><path d="M12 2a15.3 15.3 0 0 0 0 20"></path></svg>',
  plus:'<svg viewBox="0 0 24 24"><path d="M12 5v14"></path><path d="M5 12h14"></path></svg>',
  faculty:'<svg viewBox="0 0 24 24"><path d="M3 21h18"></path><path d="M5 21V10l7-4 7 4v11"></path><path d="M9 21v-6h6v6"></path><path d="M9 10h.01"></path><path d="M15 10h.01"></path></svg>',
  course:'<svg viewBox="0 0 24 24"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"></path><path d="M4 4.5A2.5 2.5 0 0 1 6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5z"></path></svg>',
  flask:'<svg viewBox="0 0 24 24"><path d="M9 2h6"></path><path d="M10 2v6l-5 9a3 3 0 0 0 2.6 4.5h8.8A3 3 0 0 0 19 17l-5-9V2"></path><path d="M7 16h10"></path></svg>',
  atom:'<svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="1.5"></circle><ellipse cx="12" cy="12" rx="9" ry="4"></ellipse><ellipse cx="12" cy="12" rx="9" ry="4" transform="rotate(60 12 12)"></ellipse><ellipse cx="12" cy="12" rx="9" ry="4" transform="rotate(120 12 12)"></ellipse></svg>',
  leaf:'<svg viewBox="0 0 24 24"><path d="M20 4c-8 0-14 6-14 14"></path><path d="M20 4c0 8-6 14-14 14"></path><path d="M6 18c0-8 6-14 14-14"></path></svg>',
  search:'<svg viewBox="0 0 24 24"><circle cx="11" cy="11" r="7"></circle><path d="M21 21l-4.3-4.3"></path></svg>',
  print:'<svg viewBox="0 0 24 24"><path d="M6 9V2h12v7"></path><path d="M6 18H4a2 2 0 0 1-2-2v-5a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v5a2 2 0 0 1-2 2h-2"></path><path d="M6 14h12v8H6z"></path></svg>',
  csv:'<svg viewBox="0 0 24 24"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path><path d="M14 2v6h6"></path><path d="M8 13h8"></path><path d="M8 17h8"></path></svg>',
  clock:'<svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"></circle><path d="M12 6v6l4 2"></path></svg>',
  category:'<svg viewBox="0 0 24 24"><path d="M4 4h7v7H4z"></path><path d="M13 4h7v7h-7z"></path><path d="M4 13h7v7H4z"></path><path d="M13 13h7v7h-7z"></path></svg>',
  filter:'<svg viewBox="0 0 24 24"><path d="M3 5h18l-7 8v5l-4 2v-7z"></path></svg>',
  school:'<svg viewBox="0 0 24 24"><path d="M22 9 12 4 2 9l10 5 10-5z"></path><path d="M6 11v5c0 1.7 2.7 3 6 3s6-1.3 6-3v-5"></path></svg>',
  medical:'<svg viewBox="0 0 24 24"><path d="M12 2v20"></path><path d="M2 12h20"></path><path d="M5 5l14 14"></path><path d="M19 5 5 19"></path></svg>',
  gear:'<svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="3"></circle><path d="M19.4 15a1.7 1.7 0 0 0 .3 1.8l.1.1a2 2 0 1 1-2.8 2.8l-.1-.1a1.7 1.7 0 0 0-1.8-.3 1.7 1.7 0 0 0-1 1.5V21a2 2 0 1 1-4 0v-.2a1.7 1.7 0 0 0-1-1.5 1.7 1.7 0 0 0-1.8.3l-.1.1a2 2 0 1 1-2.8-2.8l.1-.1A1.7 1.7 0 0 0 4.6 15a1.7 1.7 0 0 0-1.5-1H3a2 2 0 1 1 0-4h.2a1.7 1.7 0 0 0 1.5-1 1.7 1.7 0 0 0-.3-1.8l-.1-.1a2 2 0 1 1 2.8-2.8l.1.1A1.7 1.7 0 0 0 9 4.6a1.7 1.7 0 0 0 1-1.5V3a2 2 0 1 1 4 0v.2a1.7 1.7 0 0 0 1 1.5 1.7 1.7 0 0 0 1.8-.3l.1-.1a2 2 0 1 1 2.8 2.8l-.1.1a1.7 1.7 0 0 0-.3 1.8 1.7 1.7 0 0 0 1.5 1h.2a2 2 0 1 1 0 4h-.2a1.7 1.7 0 0 0-1.5 1z"></path></svg>'
};
function icon(name) { return ICONS[name] || ICONS.flask; }
function facultyIcon(id) {
  const map = {pharma:'flask', science:'atom', medicine:'medical', eng:'gear', vet:'medical', agri:'leaf', cs:'category', dental:'medical', pt:'medical', nutri:'leaf', applied:'atom', sec1:'school', sec2:'school', sec3:'school'};
  return icon(map[id] || 'faculty');
}
function expIcon(branch) { return icon(branch === 'Biology' ? 'leaf' : branch === 'Physics' ? 'atom' : 'flask'); }
const FACULTY_TRANSLATIONS = {
  pharma:{en:'Faculty of Pharmacy', ar:'كلية الصيدلة', fr:'Faculté de pharmacie', es:'Facultad de Farmacia', de:'Fakultät für Pharmazie'},
  science:{en:'Faculty of Science', ar:'كلية العلوم', fr:'Faculté des sciences', es:'Facultad de Ciencias', de:'Fakultät für Naturwissenschaften'},
  medicine:{en:'Faculty of Medicine', ar:'كلية الطب البشري', fr:'Faculté de médecine', es:'Facultad de Medicina', de:'Medizinische Fakultät'},
  eng:{en:'Faculty of Engineering', ar:'كلية الهندسة', fr:'Faculté d’ingénierie', es:'Facultad de Ingeniería', de:'Fakultät für Ingenieurwesen'},
  vet:{en:'Faculty of Veterinary Medicine', ar:'كلية الطب البيطري', fr:'Faculté de médecine vétérinaire', es:'Facultad de Veterinaria', de:'Fakultät für Veterinärmedizin'},
  agri:{en:'Faculty of Agriculture', ar:'كلية الزراعة', fr:'Faculté d’agriculture', es:'Facultad de Agricultura', de:'Fakultät für Landwirtschaft'},
  cs:{en:'Faculty of Computers and Information', ar:'كلية الحاسبات والمعلومات', fr:'Faculté d’informatique', es:'Facultad de Informática', de:'Fakultät für Informatik'},
  dental:{en:'Faculty of Dentistry', ar:'كلية طب الأسنان', fr:'Faculté de médecine dentaire', es:'Facultad de Odontología', de:'Fakultät für Zahnmedizin'},
  pt:{en:'Faculty of Physical Therapy', ar:'كلية العلاج الطبيعي', fr:'Faculté de physiothérapie', es:'Facultad de Fisioterapia', de:'Fakultät für Physiotherapie'},
  nutri:{en:'Nutrition Program', ar:'برنامج التغذية', fr:'Programme de nutrition', es:'Programa de Nutrición', de:'Ernährungsprogramm'},
  applied:{en:'Faculty of Applied Medical Sciences', ar:'كلية العلوم الطبية التطبيقية', fr:'Faculté des sciences médicales appliquées', es:'Facultad de Ciencias Médicas Aplicadas', de:'Fakultät für angewandte medizinische Wissenschaften'}
};

// ===========================
// LANGUAGE + CUSTOM STORAGE
// ===========================
const I18N = {
  ar: {
    dir:'rtl', title:'مُرشد التجارب الافتراضية للأساتذة', subtitle:'Mapping سريع لتجارب PraxiLabs على كورسات وكليات جامعاتكم',
    programs:'12 كلية وبرنامج', subjects:'كيمياء • أحياء • فيزياء', facultyLabel:'اختر الكلية / المرحلة', language:'اللغة', choose:'-- اختر من القائمة --', addBtn:'إضافة كلية / كورس / تجربة',
    uniGroup:'الكليات الجامعية', secGroup:'المرحلة الثانوية', loading:'جاري التحميل...', totalExp:'{n}+ تجربة موزَّعة',
    welcomeTitle:'اختر كلية من القائمة', welcomeText:'اختر كلية أو مرحلة دراسية من القائمة بالأعلى لعرض التجارب والكورسات المناسبة',
    courses:'كورس', experiments:'تجربة في المنصة', print:'طباعة', csv:'تحميل CSV', totalExperiments:'إجمالي التجارب', minutes:'دقيقة محتوى', scientificCategory:'تصنيف علمي', course:'كورس', chooseCourse:'اختر الكورس', search:'ابحث عن تجربة...', filter:'فلتر:', all:'الكل', noMatch:'لا توجد تجارب مطابقة', min:'دقيقة', note:'<span>التجارب المعروضة من مكتبة PraxiLabs فقط. يمكنك إضافة كلية أو كورس أو تجربة مخصصة من زر الإضافة.</span>',
    modalTitle:'إضافة كلية / كورس / تجربة', modalDesc:'أضف كلية أو كورس، واختر تجارب موجودة أو أضف تجربة جديدة حتى لو غير متاحة حالياً في PraxiLabs.', facName:'اسم الكلية / البرنامج / المرحلة', courseName:'اسم الكورس / المادة', customExp:'إضافة تجربة جديدة غير موجودة في PraxiLabs حالياً', branch:'الفرع', category:'التصنيف', duration:'المدة بالدقائق', chooseExisting:'أو اختر تجارب موجودة', cancel:'إلغاء', save:'حفظ', required:'من فضلك أدخل اسم الكلية والكورس', chooseOne:'اختر تجربة واحدة على الأقل أو أضف تجربة جديدة',
    Biology:'أحياء', Chemistry:'كيمياء', Physics:'فيزياء', Custom:'مخصص', sec1:'الصف الأول الثانوي', sec2:'الصف الثاني الثانوي', sec3:'الصف الثالث الثانوي', 'كيمياء':'كيمياء', 'أحياء':'أحياء', 'فيزياء':'فيزياء'
  },
  en: {
    dir:'ltr', title:'Virtual Experiments Mapping Guide', subtitle:'Quick mapping of PraxiLabs experiments to faculties, courses, and school subjects',
    programs:'12 faculties/programs', subjects:'Chemistry • Biology • Physics', facultyLabel:'Select faculty / stage', language:'Language', choose:'-- Select from list --', addBtn:'Add faculty / course / experiment',
    uniGroup:'University faculties', secGroup:'Secondary school', loading:'Loading...', totalExp:'{n}+ mapped experiments',
    welcomeTitle:'Select a faculty', welcomeText:'Select a faculty or school stage from the list above to view matching courses and experiments.',
    courses:'courses', experiments:'experiments on platform', print:'Print', csv:'Download CSV', totalExperiments:'Total experiments', minutes:'content minutes', scientificCategory:'scientific categories', course:'course', chooseCourse:'Select course', search:'Search for an experiment...', filter:'Filter:', all:'All', noMatch:'No matching experiments', min:'min', note:'<span>Displayed experiments are from the PraxiLabs library only. You can add a custom faculty, course, or experiment using the add button.</span>',
    modalTitle:'Add faculty / course / experiment', modalDesc:'Add a faculty or course, select existing experiments, or add a new experiment even if it is not currently available in PraxiLabs.', facName:'Faculty / program / stage name', courseName:'Course / subject name', customExp:'Add a new experiment not currently in PraxiLabs', branch:'Branch', category:'Category', duration:'Duration in minutes', chooseExisting:'Or select existing experiments', cancel:'Cancel', save:'Save', required:'Please enter faculty and course names', chooseOne:'Select at least one experiment or add a new experiment',
    Biology:'Biology', Chemistry:'Chemistry', Physics:'Physics', Custom:'Custom', sec1:'First secondary grade', sec2:'Second secondary grade', sec3:'Third secondary grade', 'كيمياء':'Chemistry', 'أحياء':'Biology', 'فيزياء':'Physics'
  },
  fr: {
    dir:'ltr', title:'Conseiller des expériences virtuelles pour enseignants', subtitle:'Mapping rapide des expériences PraxiLabs avec les facultés et les cours', programs:'12 facultés/programmes', subjects:'Chimie • Biologie • Physique', facultyLabel:'Choisir la faculté / le niveau', language:'Langue', choose:'-- Choisir dans la liste --', addBtn:'Ajouter faculté / cours / expérience', uniGroup:'Facultés universitaires', secGroup:'Secondaire', loading:'Chargement...', totalExp:'{n}+ expériences mappées', welcomeTitle:'Choisissez une faculté', welcomeText:'Choisissez une faculté ou un niveau scolaire pour afficher les cours et expériences correspondants.', courses:'cours', experiments:'expériences sur la plateforme', print:'Imprimer', csv:'Télécharger CSV', totalExperiments:'Total des expériences', minutes:'minutes de contenu', scientificCategory:'catégories scientifiques', course:'cours', chooseCourse:'Choisir le cours', search:'Rechercher une expérience...', filter:'Filtre :', all:'Tout', noMatch:'Aucune expérience correspondante', min:'min', note:'<span>Les expériences affichées proviennent uniquement de la bibliothèque PraxiLabs. Vous pouvez ajouter une faculté, un cours ou une expérience personnalisée.</span>', modalTitle:'Ajouter faculté / cours / expérience', modalDesc:'Ajoutez une faculté ou un cours, sélectionnez des expériences existantes ou ajoutez une nouvelle expérience même si elle n’est pas disponible actuellement dans PraxiLabs.', facName:'Nom de la faculté / programme / niveau', courseName:'Nom du cours / matière', customExp:'Ajouter une nouvelle expérience non disponible actuellement dans PraxiLabs', branch:'Branche', category:'Catégorie', duration:'Durée en minutes', chooseExisting:'Ou choisir des expériences existantes', cancel:'Annuler', save:'Enregistrer', required:'Veuillez saisir le nom de la faculté et du cours', chooseOne:'Choisissez au moins une expérience ou ajoutez une nouvelle expérience', Biology:'Biologie', Chemistry:'Chimie', Physics:'Physique', Custom:'Personnalisé', sec1:'Première année secondaire', sec2:'Deuxième année secondaire', sec3:'Troisième année secondaire', 'كيمياء':'Chimie', 'أحياء':'Biologie', 'فيزياء':'Physique'
  },
  es: {
    dir:'ltr', title:'Asesor de experimentos virtuales para profesores', subtitle:'Mapeo rápido de experimentos PraxiLabs con facultades y cursos', programs:'12 facultades/programas', subjects:'Química • Biología • Física', facultyLabel:'Seleccionar facultad / etapa', language:'Idioma', choose:'-- Seleccionar de la lista --', addBtn:'Añadir facultad / curso / experimento', uniGroup:'Facultades universitarias', secGroup:'Secundaria', loading:'Cargando...', totalExp:'{n}+ experimentos asignados', welcomeTitle:'Seleccione una facultad', welcomeText:'Seleccione una facultad o etapa escolar para ver cursos y experimentos compatibles.', courses:'cursos', experiments:'experimentos en la plataforma', print:'Imprimir', csv:'Descargar CSV', totalExperiments:'Total de experimentos', minutes:'minutos de contenido', scientificCategory:'categorías científicas', course:'curso', chooseCourse:'Seleccionar curso', search:'Buscar experimento...', filter:'Filtro:', all:'Todo', noMatch:'No hay experimentos coincidentes', min:'min', note:'<span>Los experimentos mostrados pertenecen solo a la biblioteca PraxiLabs. Puede añadir una facultad, curso o experimento personalizado.</span>', modalTitle:'Añadir facultad / curso / experimento', modalDesc:'Añada una facultad o curso, seleccione experimentos existentes o añada un experimento nuevo aunque no esté disponible actualmente en PraxiLabs.', facName:'Nombre de facultad / programa / etapa', courseName:'Nombre del curso / asignatura', customExp:'Añadir experimento nuevo no disponible actualmente en PraxiLabs', branch:'Rama', category:'Categoría', duration:'Duración en minutos', chooseExisting:'O seleccionar experimentos existentes', cancel:'Cancelar', save:'Guardar', required:'Introduzca el nombre de la facultad y del curso', chooseOne:'Seleccione al menos un experimento o añada uno nuevo', Biology:'Biología', Chemistry:'Química', Physics:'Física', Custom:'Personalizado', sec1:'Primer curso de secundaria', sec2:'Segundo curso de secundaria', sec3:'Tercer curso de secundaria', 'كيمياء':'Química', 'أحياء':'Biología', 'فيزياء':'Física'
  },
  de: {
    dir:'ltr', title:'Berater für virtuelle Experimente für Lehrkräfte', subtitle:'Schnelles Mapping von PraxiLabs-Experimenten zu Fakultäten und Kursen', programs:'12 Fakultäten/Programme', subjects:'Chemie • Biologie • Physik', facultyLabel:'Fakultät / Stufe auswählen', language:'Sprache', choose:'-- Aus Liste auswählen --', addBtn:'Fakultät / Kurs / Experiment hinzufügen', uniGroup:'Universitätsfakultäten', secGroup:'Sekundarstufe', loading:'Wird geladen...', totalExp:'{n}+ zugeordnete Experimente', welcomeTitle:'Fakultät auswählen', welcomeText:'Wählen Sie eine Fakultät oder Schulstufe aus, um passende Kurse und Experimente anzuzeigen.', courses:'Kurse', experiments:'Experimente auf der Plattform', print:'Drucken', csv:'CSV herunterladen', totalExperiments:'Experimente gesamt', minutes:'Inhaltsminuten', scientificCategory:'wissenschaftliche Kategorien', course:'Kurs', chooseCourse:'Kurs auswählen', search:'Experiment suchen...', filter:'Filter:', all:'Alle', noMatch:'Keine passenden Experimente', min:'Min.', note:'<span>Die angezeigten Experimente stammen nur aus der PraxiLabs-Bibliothek. Sie können eine benutzerdefinierte Fakultät, einen Kurs oder ein Experiment hinzufügen.</span>', modalTitle:'Fakultät / Kurs / Experiment hinzufügen', modalDesc:'Fügen Sie eine Fakultät oder einen Kurs hinzu, wählen Sie bestehende Experimente aus oder fügen Sie ein neues Experiment hinzu, auch wenn es derzeit nicht in PraxiLabs verfügbar ist.', facName:'Name der Fakultät / des Programms / der Stufe', courseName:'Name des Kurses / Fachs', customExp:'Neues Experiment hinzufügen, das derzeit nicht in PraxiLabs verfügbar ist', branch:'Fachbereich', category:'Kategorie', duration:'Dauer in Minuten', chooseExisting:'Oder bestehende Experimente auswählen', cancel:'Abbrechen', save:'Speichern', required:'Bitte Fakultäts- und Kursnamen eingeben', chooseOne:'Wählen Sie mindestens ein Experiment aus oder fügen Sie ein neues hinzu', Biology:'Biologie', Chemistry:'Chemie', Physics:'Physik', Custom:'Benutzerdefiniert', sec1:'Erste Sekundarstufe', sec2:'Zweite Sekundarstufe', sec3:'Dritte Sekundarstufe', 'كيمياء':'Chemie', 'أحياء':'Biologie', 'فيزياء':'Physik'
  }
};

let currentLang = localStorage.getItem('pl_lang') || 'en';
let customCourses = JSON.parse(localStorage.getItem('pl_customCourses') || '{}');
let customFaculties = JSON.parse(localStorage.getItem('pl_customFaculties') || '[]');
let customExperiments = JSON.parse(localStorage.getItem('pl_customExperiments') || '{}');
Object.assign(EXPS, customExperiments);
customFaculties.forEach(f => { if (!FACULTIES.some(x => x.id === f.id)) FACULTIES.push(f); });

function t(key) { return (I18N[currentLang] && I18N[currentLang][key]) || I18N.ar[key] || key; }
function saveCustomData() {
  localStorage.setItem('pl_customCourses', JSON.stringify(customCourses));
  localStorage.setItem('pl_customFaculties', JSON.stringify(customFaculties));
  localStorage.setItem('pl_customExperiments', JSON.stringify(customExperiments));
}
function translateName(name) { return t(name) || name; }
function displayFacultyName(f) {
  if (SECONDARY.some(s => s.id === f.id)) return t(f.id);
  return (FACULTY_TRANSLATIONS[f.id] && FACULTY_TRANSLATIONS[f.id][currentLang]) || f.name;
}
function displayCourseName(name) {
  if (t(name) !== name) return t(name);
  if (name.includes('/')) {
    const parts = name.split('/').map(s => s.trim());
    if (currentLang === 'ar') return parts[0];
    return parts[1] || parts[0];
  }
  return name;
}
function branchLabel(branch) { return t(branch) || branch; }

let currentFac = null;
let currentCrse = null;
let activeCat = "all";
let searchQuery = "";

function applyLanguage() {
  document.documentElement.lang = currentLang;
  document.documentElement.dir = t('dir');
  document.body.dir = t('dir');
  const ids = {
    appTitle:'title', appSubtitle:'subtitle', programsBadge:'programs', subjectsBadge:'subjects',
    facultyLabel:'facultyLabel',
    welcomeTitle:'welcomeTitle', welcomeText:'welcomeText', modalTitle:'modalTitle', modalDesc:'modalDesc',
    newFacLabel:'facName', newCourseLabel:'courseName', customExpLabel:'customExp',
    customBranchLabel:'branch', customCatLabel:'category', customDurLabel:'duration',
    chooseExpLabel:'chooseExisting', cancelBtn:'cancel', saveBtn:'save'
  };
  Object.entries(ids).forEach(([id,key]) => {
    const el = document.getElementById(id);
    if (el) el.innerHTML = t(key);
  });
  const langDropdown = document.getElementById('langDropdown');
  if (langDropdown) langDropdown.value = currentLang;
  const langIconSlot = document.getElementById('langIconSlot');
  if (langIconSlot) langIconSlot.innerHTML = icon('globe');
  const addTopBtn = document.getElementById('addTopBtn');
  if (addTopBtn) addTopBtn.innerHTML = `<span class="inline-icon">${icon('plus')}</span><span>${t('addBtn')}</span>`;
}

function changeLanguage(lang) {
  currentLang = lang;
  localStorage.setItem('pl_lang', lang);
  applyLanguage();
  buildSidebar();
  if (currentFac) selectFac(currentFac.id);
}

function buildSidebar() {
  applyLanguage();
  const facultyDropdown = document.getElementById('facultyDropdown');
  facultyDropdown.innerHTML = `<option value="">${t('choose')}</option>`;

  const universityGroup = document.createElement('optgroup');
  universityGroup.label = t('uniGroup');
  FACULTIES.forEach(f => {
    const option = document.createElement('option');
    option.value = f.id;
    const cnt = Object.values(f.courses || {}).reduce((s,a) => s+a.length, 0);
    option.textContent = `${displayFacultyName(f)} (${cnt})`;
    universityGroup.appendChild(option);
  });
  facultyDropdown.appendChild(universityGroup);

  const secondaryGroup = document.createElement('optgroup');
  secondaryGroup.label = t('secGroup');
  SECONDARY.forEach(s => {
    const option = document.createElement('option');
    option.value = s.id;
    option.textContent = `${displayFacultyName(s)}`;
    secondaryGroup.appendChild(option);
  });
  facultyDropdown.appendChild(secondaryGroup);

  let total = 0;
  FACULTIES.forEach(f => Object.values(f.courses || {}).forEach(a => total += a.length));
  SECONDARY.forEach(s => Object.values(s.courses || {}).forEach(a => total += a.length));
  document.getElementById('totalExpsHeader').textContent = t('totalExp').replace('{n}', total);
}

function selectFac(id) {
  const facultyDropdown = document.getElementById('facultyDropdown');
  if (facultyDropdown && facultyDropdown.value !== id) facultyDropdown.value = id;
  const fac = [...FACULTIES, ...SECONDARY].find(f => f.id === id);
  if (!fac) return;
  currentFac = fac;
  activeCat = "all";
  searchQuery = "";
  const courses = {...fac.courses, ...(customCourses[id] || {})};
  currentCrse = Object.keys(courses)[0];
  renderMain(fac, courses);
}

function renderMain(fac, courses) {
  const main = document.getElementById('mainArea');
  const allExps = Object.values(courses).flat();
  const total = allExps.length;
  const totalMins = allExps.reduce((s,n) => s + (EXPS[n]?.d || 0), 0);
  const uniqCats = new Set(allExps.map(n => EXPS[n]?.c || '')).size;

  main.innerHTML = `
    <div class="course-header">
      <div>
        <div class="course-title title-with-icon"><span class="inline-icon">${facultyIcon(fac.id)}</span><span>${displayFacultyName(fac)}</span></div>
        <div class="course-subtitle">${Object.keys(courses).length} ${t('courses')} • ${total} ${t('experiments')}</div>
      </div>
      <div style="display:flex;gap:8px;flex-wrap:wrap">
        <button class="export-btn" onclick="window.print()"><span class="inline-icon">${icon('print')}</span><span>${t('print')}</span></button>
        <button class="export-btn" onclick="exportCSV()"><span class="inline-icon">${icon('csv')}</span><span>${t('csv')}</span></button>
      </div>
    </div>
    <div class="stats-row">
      <div class="stat-card"><span class="stat-icon">${icon('flask')}</span><div class="stat-val">${total}</div><div class="stat-lbl">${t('totalExperiments')}</div></div>
      <div class="stat-card"><span class="stat-icon">${icon('clock')}</span><div class="stat-val">${totalMins}</div><div class="stat-lbl">${t('minutes')}</div></div>
      <div class="stat-card"><span class="stat-icon">${icon('category')}</span><div class="stat-val">${uniqCats}</div><div class="stat-lbl">${t('scientificCategory')}</div></div>
      <div class="stat-card"><span class="stat-icon">${icon('course')}</span><div class="stat-val">${Object.keys(courses).length}</div><div class="stat-lbl">${t('course')}</div></div>
    </div>
    <div class="course-select-wrap">
      <label for="courseDropdown">${t('chooseCourse')}</label>
      <select id="courseDropdown" class="course-dropdown" onchange="onCourseChange(this.value)"></select>
    </div>
    <div class="search-bar"><span class="inline-icon">${icon('search')}</span><input type="text" placeholder="${t('search')}" oninput="onSearch(this.value)"></div>
    <div class="cat-row" id="catRow"></div>
    <div class="note-banner">${t('note')}</div>
    <div id="expGrid" class="exp-grid"></div>
  `;

  const dropdown = document.getElementById('courseDropdown');
  dropdown.innerHTML = '';
  Object.keys(courses).forEach(c => {
    const option = document.createElement('option');
    option.value = c;
    option.textContent = displayCourseName(c);
    if (c === currentCrse) option.selected = true;
    dropdown.appendChild(option);
  });

  window.currentCourses = courses;
  renderExps(courses);
}

function onCourseChange(courseName) {
  currentCrse = courseName;
  activeCat = "all";
  searchQuery = "";

  const searchInput = document.querySelector('.search-bar input');
  if (searchInput) searchInput.value = '';

  renderExps(window.currentCourses || {});
}

function renderExps(courses) {
  const exps = (courses || Object.values({...(currentFac?.courses||{}), ...(customCourses[currentFac?.id]||{})}))[currentCrse] ||
    (currentFac?.courses?.[currentCrse] || []);

  let filtered = exps.filter(n => EXPS[n]);
  if (activeCat !== "all") filtered = filtered.filter(n => EXPS[n]?.b === activeCat);
  if (searchQuery) filtered = filtered.filter(n => n.toLowerCase().includes(searchQuery.toLowerCase()));

  const catRow = document.getElementById('catRow');
  if (catRow) {
    const allCats = [...new Set(exps.filter(n=>EXPS[n]).map(n => EXPS[n].b))];
    catRow.innerHTML = `<span class="cat-label title-with-icon"><span class="inline-icon">${icon('filter')}</span><span>${t('filter')}</span></span>`;
    const allPill = document.createElement('span');
    allPill.className = 'cat-pill cat-all' + (activeCat === 'all' ? ' active' : '');
    allPill.textContent = `${t('all')} (${exps.length})`;
    allPill.onclick = () => { activeCat = 'all'; renderExps(courses); };
    catRow.appendChild(allPill);
    allCats.forEach(cat => {
      const cnt = exps.filter(n => EXPS[n]?.b === cat).length;
      const p = document.createElement('span');
      const cls = cat === 'Biology' ? 'cat-bio' : cat === 'Chemistry' ? 'cat-chem' : cat === 'Physics' ? 'cat-phys' : 'cat-all';
      p.className = `cat-pill ${cls}` + (activeCat === cat ? ' active' : '');
      p.textContent = `${branchLabel(cat)} (${cnt})`;
      p.onclick = () => { activeCat = cat; renderExps(courses); };
      catRow.appendChild(p);
    });
  }

  const grid = document.getElementById('expGrid');
  if (!grid) return;
  if (!filtered.length) {
    grid.innerHTML = `<div class="empty-state" style="grid-column:1/-1"><div class="icon inline-icon">${icon('flask')}</div><p>${t('noMatch')}</p></div>`;
    return;
  }
  grid.innerHTML = '';
  filtered.forEach(name => {
    const e = EXPS[name];
    const bc = e.b === 'Biology' ? 'badge-bio' : e.b === 'Chemistry' ? 'badge-chem' : 'badge-phys';
    const card = document.createElement('div');
    card.className = 'exp-card';
    card.innerHTML = `
      <div class="exp-icon-tile">${expIcon(e.b)}</div>
      <div class="exp-name">${name}</div>
      <div class="exp-footer">
        <span class="branch-badge ${bc}">${branchLabel(e.b)}</span>
        <span class="exp-cat-tag">${e.c || ''}</span>
        <span class="exp-dur"><span class="inline-icon">${icon('clock')}</span> ${e.d || 0} ${t('min')}</span>
      </div>`;
    grid.appendChild(card);
  });
}

function onSearch(val) {
  searchQuery = val;
  const courses = {...(currentFac?.courses||{}), ...(customCourses[currentFac?.id]||{})};
  renderExps(courses);
}

function openAddModal() {
  applyLanguage();
  document.getElementById('newFacName').value = currentFac ? displayFacultyName(currentFac) : '';
  document.getElementById('newCrseName').value = currentCrse ? displayCourseName(currentCrse) : '';
  document.getElementById('customExpName').value = '';
  document.getElementById('customExpCat').value = '';
  document.getElementById('customExpDur').value = 10;

  const cb = document.getElementById('expCheckboxes');
  cb.innerHTML = '';
  Object.keys(EXPS).sort().forEach(name => {
    const label = document.createElement('label');
    label.className = 'exp-check';
    const e = EXPS[name];
    label.innerHTML = `<input type="checkbox" value="${name}"><span>${name} <small style="color:#9ca3af">(${branchLabel(e.b)})</small></span>`;
    cb.appendChild(label);
  });
  document.getElementById('addModal').classList.add('open');
}

function closeModal() {
  document.getElementById('addModal').classList.remove('open');
}

function normalizeId(txt) {
  return 'custom_' + txt.toLowerCase().replace(/[^a-z0-9\u0600-\u06FF]+/gi,'_').slice(0,40) + '_' + Date.now().toString(36);
}

function saveNewCourse() {
  const facName = document.getElementById('newFacName').value.trim();
  const crseName = document.getElementById('newCrseName').value.trim();
  if (!facName || !crseName) { alert(t('required')); return; }

  let selected = [...document.querySelectorAll('#expCheckboxes input:checked')].map(i => i.value);
  const customName = document.getElementById('customExpName').value.trim();
  if (customName) {
    const branch = document.getElementById('customExpBranch').value || 'Custom';
    const category = document.getElementById('customExpCat').value.trim() || branch;
    const duration = Number(document.getElementById('customExpDur').value || 10);
    EXPS[customName] = { b: branch, c: category, d: duration };
    customExperiments[customName] = EXPS[customName];
    selected.push(customName);
  }

  selected = [...new Set(selected)];
  if (!selected.length) { alert(t('chooseOne')); return; }

  let fac = [...FACULTIES, ...SECONDARY].find(f => f.name === facName || displayFacultyName(f) === facName);
  if (!fac) {
    fac = {id: normalizeId(facName), name: facName, icon: '📚', color: '#f3f4f6', courses: {}};
    FACULTIES.push(fac);
    customFaculties.push(fac);
  }

  if (!customCourses[fac.id]) customCourses[fac.id] = {};
  if (!fac.courses) fac.courses = {};
  const existing = fac.courses[crseName] || customCourses[fac.id][crseName] || [];
  const merged = [...new Set([...existing, ...selected])];
  customCourses[fac.id][crseName] = merged;
  fac.courses[crseName] = merged;

  saveCustomData();
  buildSidebar();
  closeModal();
  selectFac(fac.id);
  currentCrse = crseName;
  renderMain(fac, {...fac.courses, ...(customCourses[fac.id] || {})});
}

function exportCSV() {
  if (!currentFac) return;
  const courses = {...(currentFac.courses||{}), ...(customCourses[currentFac.id]||{})};
  let csv = '\uFEFF"الكلية","الكورس","التجربة","التصنيف","الفرع","المدة (دقيقة)"\n';
  Object.entries(courses).forEach(([crse, exps]) => {
    exps.forEach(name => {
      const e = EXPS[name] || {};
      csv += `"${currentFac.name}","${crse}","${name}","${e.c||''}","${e.b||''}","${e.d||''}"\n`;
    });
  });
  const blob = new Blob([csv], {type:'text/csv;charset=utf-8;'});
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = `mapping_${currentFac.name.replace(/\s/g,'_')}.csv`;
  a.click();
}

applyLanguage();
buildSidebar();
</script>
</body>
</html>
