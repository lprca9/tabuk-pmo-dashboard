<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <title>PMO – Tabuk Health Cluster</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --primary: #227ab4;
      --primary-dark: #17517b;
      --accent: #20b399;
      --danger: #e11d48;
      --white: #ffffff;
      --bg: #f3f6fb;
      --bg-soft: #eef4fb;
      --text-main: #113b57;
      --text-muted: #6b7280;
      --border: #dde3ea;
      --radius-lg: 18px;
      --radius-md: 13px;
      --shadow-soft: 0 10px 30px rgba(34,122,180,0.10);
      --shadow-hover: 0 12px 35px rgba(34,122,180,0.18);
      --transition: all 0.25s cubic-bezier(0.25, 0.8, 0.25, 1);
    }
    * { box-sizing: border-box; }

    body {
      font-family:'Cairo',Arial,sans-serif;
      background:var(--bg);
      color:var(--text-main);
      margin:0;
    }
    .centered {display:flex;flex-direction:column;align-items:center;justify-content:center;}

    /* شاشة الدخول */
    #login-screen {
      min-height:100vh;
      background:
        radial-gradient(circle at top left,#e4f3ff 0,#f3f6fb 50%,transparent 70%),
        radial-gradient(circle at bottom right,#e1f7f3 0,#f3f6fb 55%,transparent 80%);
      padding:16px;
      transition:var(--transition);
    }
    .login-card {
      background:var(--white);
      border-radius:var(--radius-lg);
      box-shadow:var(--shadow-soft);
      max-width:410px;
      width:100%;
      margin:40px auto;
      padding:28px 24px 26px;
      border:1px solid var(--border);
      display:flex;
      flex-direction:column;
      align-items:center;
      transition:var(--transition);
    }
    .login-card:hover {box-shadow:var(--shadow-hover);}
    .logo-row img {width:90px;height:auto;margin-bottom:4px;}
    .login-title {font-size:19px;font-weight:600;color:var(--primary);margin-top:4px;}
    .login-subtitle {
      color:var(--primary-dark);
      font-size:13px;
      font-weight:400;
      margin-bottom:14px;
      text-align:center;
    }
    .login-form{width:100%;margin-top:10px;}
    .form-group{margin-bottom:10px;font-size:13px;}
    .form-group label{display:block;margin-bottom:4px;}
    .form-control{
      width:100%;
      padding:9px 10px;
      border-radius:7px;
      border:1px solid var(--border);
      font-family:inherit;
      font-size:13px;
      background:#f9fbff;
      transition:var(--transition);
    }
    .form-control:focus{
      outline:none;
      border-color:var(--primary);
      box-shadow:0 0 0 1px rgba(34,122,180,.15);
      background:#ffffff;
    }
    .btn-primary{
      width:100%;
      background:linear-gradient(90deg,#227ab4,#17517b);
      color:var(--white);
      border:none;
      border-radius:999px;
      font-size:15px;
      font-weight:600;
      padding:11px;
      margin-top:10px;
      cursor:pointer;
      font-family:inherit;
      transition:var(--transition);
      position:relative;
      overflow:hidden;
    }
    .btn-primary:hover{
      filter:brightness(1.05);
      transform:translateY(-2px);
      box-shadow:0 6px 18px rgba(34,122,180,.25);
    }
    .btn-primary:active{transform:translateY(0);}
    .login-footer{
      margin-top:12px;
      font-size:11px;
      color:var(--text-muted);
      text-align:center;
      line-height:1.6;
    }
    .demo-note{
      margin-top:8px;
      font-size:11px;
      color:var(--text-muted);
      text-align:center;
      line-height:1.7;
    }
    .login-hint {
      margin-top:10px;
      font-size:11px;
      background:#f1f5f9;
      border-radius:10px;
      padding:8px 10px;
      color:var(--text-muted);
      width:100%;
    }
    .login-hint strong {color:var(--primary-dark);}

    /* هيكل التطبيق */
    #app-shell {display:none;}
    .app-layout{
      display:grid;
      grid-template-columns:230px minmax(0,1fr);
      min-height:100vh;
    }
    .sidebar{
      background:linear-gradient(180deg,#16324d,#102537);
      color:#e7f7ff;
      display:flex;
      flex-direction:column;
      padding:20px 14px;
      transition:var(--transition);
    }
    .sidebar-logo img{width:78px;margin-bottom:6px;display:block;}
    .sidebar-title{
      font-weight:600;
      font-size:14px;
      color:#ffffff;
      margin-bottom:6px;
    }
    .sidebar-subtitle{
      font-size:11px;
      color:#9fb3c8;
    }
    .sidebar-menu{margin:18px 0;display:flex;flex-direction:column;gap:6px;}
    .sidebar-item{
      padding:9px 10px;
      border-radius:9px;
      display:flex;
      align-items:center;
      gap:9px;
      font-size:13px;
      cursor:pointer;
      transition:var(--transition);
      color:#d4e4f4;
    }
    .sidebar-item.active,.sidebar-item:hover{
      background:#e3f5fe;
      color:#17517b;
      transform:translateX(-4px);
      box-shadow:0 4px 12px rgba(34,122,180,.15);
    }
    .sidebar-footer{
      margin-top:auto;
      font-size:11px;
      color:#9fb3c8;
      line-height:1.6;
    }

    .app-header{
      height:64px;
      background:var(--white);
      display:flex;
      align-items:center;
      justify-content:space-between;
      padding:0 18px;
      border-bottom:1px solid var(--border);
      position:sticky;
      top:0;
      z-index:5;
      transition:var(--transition);
    }
    .header-left{display:flex;align-items:center;gap:10px;}
    .header-title{font-size:15px;font-weight:600;color:var(--primary-dark);}
    .header-meta{font-size:11px;color:var(--text-muted);}
    .header-meta span{margin-inline-start:8px;}

    .user-chip{
      display:flex;
      align-items:center;
      gap:7px;
      background:#e0f2fe;
      color:#227ab4;
      border-radius:999px;
      padding:4px 12px;
      font-size:12px;
      transition:var(--transition);
    }
    .user-role-badge{
      background:#f4f4ff;
      color:#4c1d95;
      padding:2px 8px;
      border-radius:999px;
      font-size:10px;
    }
    .btn-logout{
      background:linear-gradient(90deg,var(--danger),#b91c1c);
      color:#fff;
      border:none;
      border-radius:999px;
      padding:6px 12px;
      font-size:11px;
      font-weight:600;
      cursor:pointer;
      margin-inline-start:8px;
      transition:var(--transition);
    }
    .btn-logout:hover{filter:brightness(1.1);transform:translateY(-1px);box-shadow:0 4px 10px rgba(225,29,72,.25);}

    .app-content{padding:18px 20px 26px;}
    .page{display:none;opacity:0;transition:opacity .3s ease;}
    .page.active{display:block;opacity:1;}

    .stats-grid{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(180px,1fr));
      gap:13px;
      margin-bottom:16px;
    }
    .stat-card{
      background:var(--white);
      border-radius:var(--radius-md);
      padding:10px 12px 13px;
      box-shadow:0 2px 10px rgba(34,122,180,.07);
      border:1px solid #e4effa;
      transition:var(--transition);
    }
    .stat-card:hover{
      transform:translateY(-3px);
      box-shadow:var(--shadow-hover);
    }
    .stat-label{font-size:12px;color:var(--text-muted);}
    .stat-value{margin-top:6px;font-size:20px;font-weight:600;}
    .stat-footer{margin-top:4px;font-size:11px;color:var(--text-muted);}
    .stat-tag{font-size:10px;padding:2px 6px;border-radius:999px;background:#e0f2fe;color:#17517b;margin-inline-start:4px;}

    .progress-bar-outer{
      width:100%;
      background:#e8f0fe;
      border-radius:999px;
      height:11px;
      overflow:hidden;
      margin-top:6px;
    }
    .progress-bar-inner{
      height:100%;
      width:72%;
      background:linear-gradient(90deg,#227ab4,#20b399);
      transition:width .4s ease;
    }

    .grid-cards{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
      gap:11px;
      max-height:calc(100vh - 210px);
      overflow-y:auto;
    }
    .facility-card{
      background:var(--white);
      border-radius:var(--radius-md);
      padding:11px 12px 9px;
      border:1px solid #d2e6fa;
      box-shadow:0 1px 7px rgba(34,122,180,.05);
      display:flex;
      flex-direction:column;
      gap:5px;
      transition:var(--transition);
      cursor:pointer;
    }
    .facility-card:hover{
      transform:translateY(-5px);
      box-shadow:var(--shadow-hover);
      border-color:#a0c4f0;
    }
    .facility-header{display:flex;align-items:center;gap:7px;}
    .facility-icon{
      width:30px;
      height:30px;
      border-radius:9px;
      background:#e0f2fe;
      color:#227ab4;
      display:flex;
      align-items:center;
      justify-content:center;
      font-size:16px;
      transition:var(--transition);
    }
    .facility-card:hover .facility-icon{
      background:var(--primary);
      color:#ffffff;
      transform:scale(1.1);
    }
    .facility-name{font-size:14px;font-weight:600;}
    .facility-type{font-size:11px;color:var(--text-muted);}
    .facility-meta{font-size:11px;color:var(--text-muted);}

    .btn-outline{
      margin-top:4px;
      padding:7px 12px;
      border-radius:999px;
      border:1px solid var(--primary);
      background:transparent;
      color:var(--primary);
      font-size:12px;
      cursor:pointer;
      font-family:inherit;
      transition:var(--transition);
    }
    .btn-outline:hover{
      background:var(--primary);
      color:var(--white);
      transform:translateY(-2px);
      box-shadow:0 4px 12px rgba(34,122,180,.2);
    }

    .filters-row{display:flex;gap:7px;margin-bottom:8px;flex-wrap:wrap;}
    .chip{
      background:#e0eefb;
      border-radius:999px;
      padding:4px 8px;
      font-size:11px;
      color:#227ab4;
      cursor:default;
      transition:var(--transition);
    }
    .chip:hover{transform:scale(1.05);}

    .table-wrapper{
      margin-top:6px;
      border-radius:var(--radius-md);
      border:1px solid var(--border);
      background:var(--white);
      box-shadow:0 1px 7px rgba(34,122,180,.06);
      overflow-x:auto;
      transition:var(--transition);
    }
    .table-wrapper:hover{box-shadow:0 3px 12px rgba(34,122,180,.1);}
    table{width:100%;border-collapse:collapse;font-size:13px;}
    th,td{
      padding:8px 10px;
      text-align:right;
      border-bottom:1px solid #e5e7eb;
      white-space:nowrap;
      transition:background .2s ease;
    }
    th{
      background:#f1f7fc;
      font-weight:600;
      color:var(--text-muted);
    }
    tr:hover td{background:#f9fbff;}
    .status-badge{
      padding:3px 8px;
      border-radius:999px;
      font-size:11px;
      display:inline-block;
      transition:var(--transition);
    }
    .status-badge:hover{transform:scale(1.1);}
    .status-active{background:#d1f7e2;color:#106f40;}
    .status-hold{background:#fff7cb;color:#a57f00;}
    .status-completed{background:#e3f5fe;color:#227ab4;}

    .admin-only-hint{
      font-size:11px;
      color:var(--text-muted);
      margin-top:4px;
    }

    /* نماذج الإدارة */
    .admin-panel{
      margin-top:12px;
      background:var(--bg-soft);
      border-radius:var(--radius-md);
      padding:10px 10px 12px;
      border:1px dashed var(--border);
      transition:var(--transition);
    }
    .admin-panel-title{
      font-size:13px;
      font-weight:600;
      color:var(--primary-dark);
      margin-bottom:6px;
    }
    .admin-form-row{
      display:flex;
      flex-wrap:wrap;
      gap:6px;
      margin-bottom:6px;
    }
    .admin-form-row .form-control{
      background:#ffffff;
      border-radius:7px;
      font-size:12px;
      padding:7px 8px;
    }
    .btn-small{
      padding:6px 10px;
      font-size:11px;
      border-radius:999px;
      border:none;
      cursor:pointer;
      font-family:inherit;
      transition:var(--transition);
    }
    .btn-small:hover{transform:translateY(-1px);}
    .btn-secondary{
      background:#e5f0ff;
      color:#17517b;
      border:1px solid #cbdaf7;
    }
    .btn-danger{
      background:var(--danger);
      color:#ffffff;
      border:none;
    }
    .btn-danger:hover{filter:brightness(1.1);}

    .empty-text{
      font-size:12px;
      color:var(--text-muted);
      padding:8px 10px;
    }

    /* التقارير */
    .reports-list{
      margin-top:8px;
      display:flex;
      flex-direction:column;
      gap:8px;
    }
    .report-card{
      background:var(--white);
      border-radius:var(--radius-md);
      padding:8px 10px;
      border:1px solid #e4effa;
      box-shadow:0 1px 6px rgba(34,122,180,.05);
      font-size:12px;
      transition:var(--transition);
    }
    .report-card:hover{
      transform:translateY(-2px);
      box-shadow:0 4px 12px rgba(34,122,180,.1);
    }
    .report-meta{font-size:11px;color:var(--text-muted);margin-bottom:4px;}
    .report-text{white-space:pre-wrap;}

    @media (max-width:900px){
      .app-layout{grid-template-columns:70px minmax(0,1fr);}
      .sidebar-title,.sidebar-subtitle,.sidebar-footer{display:none;}
      .sidebar-item span{display:none;}
    }
    @media (max-width:700px){
      .login-card{max-width:100%;margin:16px;}
      .facility-card,.stat-card{font-size:12px;}
      .facility-name{font-size:12px;}
      .sidebar-logo img{width:56px;}
      .app-content{padding-inline:10px;}
    }
  </style>
</head>
<body>
  <!-- شاشة تسجيل الدخول -->
  <section id="login-screen" class="centered">
    <div class="login-card">
      <div class="logo-row centered">
        <img src="logo.jpeg" alt="تجمع تبوك الصحي" />
      </div>
      <div class="login-title">تسجيل الدخول</div>
      <div class="login-subtitle">PMO – Tabuk Projects Monitoring System</div>
      <form class="login-form" onsubmit="handleLogin(event)">
        <div class="form-group">
          <label for="username">اسم المستخدم</label>
          <input class="form-control" id="username" type="text" placeholder="admin_pmo أو n10" required />
        </div>
        <div class="form-group">
          <label for="password">كلمة المرور</label>
          <input class="form-control" id="password" type="password" placeholder="12345678" required />
        </div>
        <button class="btn-primary" type="submit">تسجيل الدخول</button>
      </form>
      <div class="login-hint">
        حساب مسؤول رئيسي (إدارة المشاريع والتقارير):<br>
        <strong>اسم المستخدم:</strong> admin_pmo &nbsp;·&nbsp; <strong>الرقم السري:</strong> 12345678<br>
        حساب عرض فقط (قراءة بدون تعديل):<br>
        <strong>اسم المستخدم:</strong> n10 &nbsp;·&nbsp; <strong>الرقم السري:</strong> 12345678
      </div>
      <div class="demo-note">
        هذه نسخة تجريبية (عرض مبدئي) لبوابة مراقبة مشاريع تجمع تبوك الصحي.<br>
        جميع الأرقام والمشاريع والتقارير الظاهرة بيانات افتراضية لأغراض العرض فقط.
      </div>
    </div>
  </section>

  <!-- هيكل التطبيق -->
  <div id="app-shell">
    <div class="app-layout">
      <aside class="sidebar">
        <div class="sidebar-logo centered">
          <img src="logo.jpeg" alt="تجمع تبوك الصحي" />
        </div>
        <div class="sidebar-title">PMO – Tabuk Cluster</div>
        <div class="sidebar-subtitle">لوحة مراقبة مشاريع التجمع</div>
        <nav class="sidebar-menu">
          <div class="sidebar-item active" data-page="dashboard-page" onclick="switchPage(this)">
            <div class="facility-icon">📊</div><span>Dashboard</span>
          </div>
          <div class="sidebar-item" data-page="hospitals-page" onclick="switchPage(this)">
            <div class="facility-icon">🏥</div><span>Hospitals Projects</span>
          </div>
          <div class="sidebar-item" data-page="phc-page" onclick="switchPage(this)">
            <div class="facility-icon">🏩</div><span>Primary Care Centers</span>
          </div>
          <div class="sidebar-item" data-page="reports-page" onclick="switchPage(this)">
            <div class="facility-icon">📈</div><span>Reports</span>
          </div>
          <div class="sidebar-item" data-page="settings-page" onclick="switchPage(this)">
            <div class="facility-icon">⚙️</div><span>Settings</span>
          </div>
        </nav>
        <div class="sidebar-footer">
          تجمع تبوك الصحي · الصحة القابضة<br>
          هذا النموذج للعرض فقط ولا يمثل بيانات تشغيلية فعلية.
        </div>
      </aside>

      <main>
        <div class="app-header">
          <div class="header-left">
            <div>
              <div class="header-title">لوحة مراقبة مشاريع تجمع تبوك الصحي</div>
              <div class="header-meta">
                <span id="today-label"></span>
              </div>
            </div>
          </div>
          <div class="user-chip">
            <span>مرحبا</span>
            <span id="current-username">user</span>
            <span id="current-role" class="user-role-badge">Viewer</span>
            <button class="btn-logout" onclick="logout()">تسجيل الخروج</button>
          </div>
        </div>

        <section class="app-content">
          <!-- Dashboard -->
          <section class="page active" id="dashboard-page">
            <div class="stats-grid">
              <div class="stat-card">
                <div class="stat-label">عدد المشاريع الكلي</div>
                <div class="stat-value" id="total-projects">0</div>
                <div class="stat-footer">
                  مجموع مشاريع المستشفيات ومراكز الرعاية.<span class="stat-tag">تجريبي</span>
                </div>
              </div>
              <div class="stat-card">
                <div class="stat-label">مشاريع المستشفيات (12 مستشفى)</div>
                <div class="stat-value" id="hosp-projects-count">0</div>
                <div class="stat-footer">مشاريع مرتبطة بمنشآت حادة وتخصصية.</div>
              </div>
              <div class="stat-card">
                <div class="stat-label">مشاريع مراكز الرعاية (عينة من 84 مركزًا)</div>
                <div class="stat-value" id="phc-projects-count">0</div>
                <div class="stat-footer">مشاريع مرتبطة بالرعاية الصحية الأولية.</div>
              </div>
              <div class="stat-card">
                <div class="stat-label">نسبة الإنجاز العامة (تقريبية)</div>
                <div class="stat-value" id="avg-progress">0%</div>
                <div class="stat-footer">متوسط نسب الإنجاز على مستوى جميع المشاريع المسجلة.</div>
              </div>
            </div>
            <div class="stat-card">
              <div class="stat-label">مخطط تقدم المشاريع (تجريبي)</div>
              <div class="progress-bar-outer">
                <div class="progress-bar-inner" id="progress-bar-inner"></div>
              </div>
              <div class="stat-footer">
                تمثيل بصري تقريبي لمستوى تقدم محفظة المشاريع الحالية في التجمع.
              </div>
            </div>
          </section>

          <!-- المستشفيات -->
          <section class="page" id="hospitals-page">
            <div class="stats-grid">
              <div class="stat-card">
                <div class="stat-label">قائمة المستشفيات التابعة لتجمع تبوك الصحي (12 مستشفى)</div>
                <div class="stat-footer">اضغط على أي مستشفى لعرض وإدارة المشاريع (للمسؤول).</div>
              </div>
            </div>
            <div class="grid-cards" id="hospitals-list">
              <!-- يمتلئ ديناميكياً من JavaScript -->
            </div>
          </section>

          <!-- مشاريع مستشفى محدد -->
          <section class="page" id="hospital-projects-page">
            <div class="stat-card">
              <div class="stat-label">مشاريع المستشفى</div>
              <div class="stat-value" id="hospital-name-label">اسم المستشفى</div>
              <div class="stat-footer">
                جميع البيانات افتراضية لغرض العرض فقط. <span id="hospital-projects-count-label"></span>
              </div>
            </div>

            <div id="hospital-admin-panel" class="admin-panel" style="display:none;">
              <div class="admin-panel-title">إدارة مشاريع المستشفى (للمسؤول فقط)</div>
              <div class="admin-form-row">
                <input id="hosp-proj-name" class="form-control" placeholder="اسم المشروع">
                <input id="hosp-proj-progress" class="form-control" placeholder="نسبة الإنجاز %" type="number" min="0" max="100">
                <select id="hosp-proj-status" class="form-control">
                  <option value="active">Active</option>
                  <option value="hold">On Hold</option>
                  <option value="completed">Completed</option>
                </select>
                <input id="hosp-proj-start" class="form-control" type="date">
                <input id="hosp-proj-owner" class="form-control" placeholder="المالك / المسؤول">
              </div>
              <button class="btn-small btn-secondary" onclick="addHospitalProject()">إضافة مشروع</button>
              <span class="admin-only-hint">التعديل والحذف متاحان من خلال زر الحذف بجانب كل مشروع.</span>
            </div>

            <div class="table-wrapper">
              <table>
                <thead>
                  <tr>
                    <th>اسم المشروع</th>
                    <th>نسبة الإنجاز</th>
                    <th>الحالة</th>
                    <th>تاريخ البدء</th>
                    <th>المالك</th>
                    <th class="admin-col">إدارة</th>
                  </tr>
                </thead>
                <tbody id="hospital-projects-body">
                  <!-- صفوف المشاريع تملاً ديناميكياً -->
                </tbody>
              </table>
            </div>
          </section>

          <!-- مراكز الرعاية الأولية -->
          <section class="page" id="phc-page">
            <div class="stats-grid">
              <div class="stat-card">
                <div class="stat-label">مراكز الرعاية الصحية الأولية (عينة من 84 مركزًا)</div>
                <div class="stat-footer">
                  القائمة الحالية لأغراض العرض، ويمكن ربطها لاحقًا ببيانات التجمع لعرض الـ 84 مركزًا كاملة.
                </div>
              </div>
            </div>
            <div class="grid-cards" id="phc-list">
              <!-- يمتلئ ديناميكياً -->
            </div>
          </section>

          <!-- مشاريع مركز رعاية محدد -->
          <section class="page" id="phc-projects-page">
            <div class="stat-card">
              <div class="stat-label">مشاريع مركز الرعاية الصحية الأولية</div>
              <div class="stat-value" id="phc-name-label">اسم المركز</div>
              <div class="stat-footer">
                جميع البيانات افتراضية لغرض العرض فقط. <span id="phc-projects-count-label"></span>
              </div>
            </div>

            <div id="phc-admin-panel" class="admin-panel" style="display:none;">
              <div class="admin-panel-title">إدارة مشاريع المركز (للمسؤول فقط)</div>
              <div class="admin-form-row">
                <input id="phc-proj-name" class="form-control" placeholder="اسم المشروع">
                <input id="phc-proj-progress" class="form-control" placeholder="نسبة الإنجاز %" type="number" min="0" max="100">
                <select id="phc-proj-status" class="form-control">
                  <option value="active">Active</option>
                  <option value="hold">On Hold</option>
                  <option value="completed">Completed</option>
                </select>
                <input id="phc-proj-start" class="form-control" type="date">
                <input id="phc-proj-owner" class="form-control" placeholder="المالك / المسؤول">
              </div>
              <button class="btn-small btn-secondary" onclick="addPhcProject()">إضافة مشروع</button>
              <span class="admin-only-hint">التعديل والحذف متاحان من خلال زر الحذف بجانب كل مشروع.</span>
            </div>

            <div class="table-wrapper">
              <table>
                <thead>
                  <tr>
                    <th>اسم المشروع</th>
                    <th>نسبة الإنجاز</th>
                    <th>الحالة</th>
                    <th>تاريخ البدء</th>
                    <th>المالك</th>
                    <th class="admin-col">إدارة</th>
                  </tr>
                </thead>
                <tbody id="phc-projects-body">
                  <!-- صفوف المشاريع تملاً ديناميكياً -->
                </tbody>
              </table>
            </div>
          </section>

          <!-- التقارير -->
          <section class="page" id="reports-page">
            <div class="stats-grid">
              <div class="stat-card">
                <div class="stat-label">إجمالي المشاريع النشطة</div>
                <div class="stat-value" id="reports-total-projects">0</div>
                <div class="stat-footer">عدد المشاريع المسجلة في النظام (مستشفيات + رعاية أولية).</div>
              </div>
              <div class="stat-card">
                <div class="stat-label">المشاريع النشطة</div>
                <div class="stat-value" id="reports-active-projects">0</div>
                <div class="stat-footer">الحالة Active على مستوى التجمع.</div>
              </div>
              <div class="stat-card">
                <div class="stat-label">المشاريع المكتملة</div>
                <div class="stat-value" id="reports-completed-projects">0</div>
                <div class="stat-footer">الحالة Completed على مستوى التجمع.</div>
              </div>
              <div class="stat-card">
                <div class="stat-label">نسبة الإنجاز المتوسطة</div>
                <div class="stat-value" id="reports-avg-progress">0%</div>
                <div class="stat-footer">احتساب تقريبي لجميع المشاريع المسجلة.</div>
              </div>
            </div>

            <div id="reports-admin-panel" class="admin-panel" style="display:none;">
              <div class="admin-panel-title">إضافة تقرير نصي من إدارة المشاريع (Admin فقط)</div>
              <div class="form-group">
                <textarea id="report-text" class="form-control" rows="3" placeholder="اكتب ملخص حالة المشاريع، الإنجازات، التحديات، والتوصيات (تجريبي)..."></textarea>
              </div>
              <button class="btn-small btn-secondary" onclick="addReport()">إضافة التقرير</button>
              <span class="admin-only-hint">
                التقارير تحفظ في الذاكرة خلال الجلسة الحالية فقط، لأغراض العرض دون تخزين فعلي.
              </span>
            </div>

            <div class="reports-list" id="reports-list">
              <!-- تقارير تملأ ديناميكياً -->
            </div>
          </section>

          <!-- الإعدادات -->
          <section class="page" id="settings-page">
            <div class="stats-grid">
              <div class="stat-card">
                <div class="stat-label">بيانات المستخدم الحالي</div>
                <div class="stat-value" style="font-size:16px;">
                  اسم المستخدم: <span id="settings-username">user</span>
                </div>
                <div class="stat-footer">
                  الدور: <span id="settings-role-label">Viewer</span> · PMO – تجمع تبوك الصحي (تجريبي)
                </div>
              </div>
            </div>

            <div class="grid-cards">
              <div class="facility-card">
                <div class="facility-header">
                  <div class="facility-icon">⚙️</div>
                  <div>
                    <div class="facility-name">إعدادات عامة</div>
                    <div class="facility-type">تهيئة واجهة النظام</div>
                  </div>
                </div>
                <div style="font-size:13px;margin-top:6px;">
                  <div class="form-group">
                    <label>لغة الواجهة</label>
                    <div>
                      <label style="font-size:12px;margin-left:8px;">
                        <input type="radio" name="lang" value="ar" checked onclick="setLanguage('ar')">
                        العربية
                      </label>
                      <label style="font-size:12px;">
                        <input type="radio" name="lang" value="en" onclick="setLanguage('en')">
                        English
                      </label>
                    </div>
                  </div>
                  <div class="form-group">
                    <label>نمط العرض</label>
                    <div style="font-size:12px;color:var(--text-muted);">
                      النمط المتاح حاليًا: <strong>الوضع النهاري (فاتح)</strong><br>
                      (يمكن إضافة الوضع الليلي في النسخ القادمة)
                    </div>
                  </div>
                </div>
              </div>

              <div class="facility-card">
                <div class="facility-header">
                  <div class="facility-icon">🔔</div>
                  <div>
                    <div class="facility-name">إعدادات التنبيهات</div>
                    <div class="facility-type">إشعارات المشاريع</div>
                  </div>
                </div>
                <div style="font-size:13px;margin-top:6px;">
                  <div class="form-group">
                    <label style="font-size:12px;">
                      <input type="checkbox" checked>
                      تنبيه عند تأخر أي مشروع عن الجدول الزمني (شكل توضيحي)
                    </label>
                  </div>
                  <div class="form-group">
                    <label style="font-size:12px;">
                      <input type="checkbox" checked>
                      تنبيه بإغلاق المشاريع المكتملة
                    </label>
                  </div>
                  <div class="form-group">
                    <label style="font-size:12px;">
                      <input type="checkbox">
                      ملخص أسبوعي لحالة المشاريع على البريد الإلكتروني
                    </label>
                  </div>
                </div>
              </div>
            </div>

            <button class="btn-primary" style="max-width:220px;margin-top:14px;" onclick="saveSettings()">
              حفظ الإعدادات
            </button>
            <div class="demo-note">
              إعدادات هذه النسخة تجريبية ولا يتم حفظها فعليًا، الهدف عرض شكل وتجربة واجهة المستخدم فقط.
            </div>
          </section>
        </section>
      </main>
    </div>
  </div>

  <script>
    // بيانات تجريبية + صلاحيات
    const USERS = {
      'admin_pmo': { password: '12345678', role: 'admin' },
      'n10':       { password: '12345678', role: 'viewer' }
    };
    let currentUser = { username: null, role: 'viewer' };

    const hospitals = [
      'مستشفى الملك خالد المدني',
      'مستشفى الوجه العام',
      'مستشفى تيماء العام',
      'مستشفى حقل العام',
      'مستشفى املج العام',
      'مستشفى ضباء العام',
      'مستشفى أشواق',
      'مستشفى البدع العام',
      'مستشفى الأطفال والولادة',
      'مجمع إرادة للصحة النفسية',
      'مستشفى الملك فهد التخصصي',
      'مستشفى أبو راكة العام'
    ];

    const phcs = [
      'مركز الرعاية الصحية الأولية - المهرجان',
      'مركز الرعاية الصحية الأولية - السليمانية',
      'مركز الرعاية الصحية الأولية - المقيطع',
      'مركز الرعاية الصحية الأولية - أبو شجرة',
      'مركز الرعاية الصحية الأولية - الخالدية',
      'مركز الرعاية الصحية الأولية - الفارعه',
      'مركز الرعاية الصحية الأولية - النشيفة',
      'مركز الرعاية الصحية الأولية - الرويضات',
      'مركز الرعاية الصحية الأولية - الروضة',
      'مركز الرعاية الصحية الأولية - النهضة',
      'مركز الرعاية الصحية الأولية - مطار تبوك'
      // يمكن إضافة بقية المراكز هنا لاحقًا
    ];

    let hospitalProjects = {};
    let phcProjects = {};
    let reports = [];

    // تهيئة بيانات تجريبية
    function initData() {
      hospitals.forEach(h => {
        hospitalProjects[h] = [
          { name: 'تطوير غرف العمليات', progress: 80, status: 'active', start: '2024-02-10', owner: 'Director of Surgery' },
          { name: 'تحديث نظام المعلومات الصحية', progress: 55, status: 'hold', start: '2024-06-01', owner: 'IT Department' },
          { name: 'إنشاء وحدة عناية مركزة إضافية', progress: 100, status: 'completed', start: '2023-11-20', owner: 'Hospital Manager' }
        ];
      });
      phcs.forEach(c => {
        phcProjects[c] = [
          { name: 'توسعة عيادات طب الأسرة', progress: 60, status: 'active', start: '2024-01-15', owner: 'Primary Care Director' },
          { name: 'تحديث منطقة الاستقبال', progress: 100, status: 'completed', start: '2023-08-01', owner: 'Center Manager' },
          { name: 'مشروع التحول الرقمي لملفات المرضى', progress: 40, status: 'hold', start: '2024-07-10', owner: 'PHC IT Lead' }
        ];
      });
      // تقرير افتراضي
      reports.push({
        text: 'هذا تقرير تجريبي يوضح شكل تقارير إدارة المشاريع على مستوى تجمع تبوك الصحي، يشمل ملخصًا لحالة المشاريع ونسبة الإنجاز والتحديات الرئيسية.',
        author: 'admin_pmo',
        date: new Date().toLocaleString('ar-SA')
      });
    }

    function handleLogin(event) {
      event.preventDefault();
      const username = document.getElementById('username').value.trim();
      const password = document.getElementById('password').value;

      const user = USERS[username];
      if (user && user.password === password) {
        currentUser = { username, role: user.role };
        document.getElementById('login-screen').style.display = 'none';
        document.getElementById('app-shell').style.display = 'block';
        document.getElementById('current-username').textContent = username;
        document.getElementById('current-role').textContent =
          user.role === 'admin' ? 'Admin' : 'Viewer';
        document.getElementById('settings-username').textContent = username;
        document.getElementById('settings-role-label').textContent =
          user.role === 'admin' ? 'Admin' : 'Viewer';

        updateAdminVisibility();
        renderHospitals();
        renderPhcs();
        updateDashboardMetrics();
        renderReports();
        updateReportsMetrics();
      } else {
        alert('بيانات الدخول غير صحيحة. استخدم admin_pmo / 12345678 أو n10 / 12345678.');
      }
    }

    function logout() {
      if (!confirm('هل أنت متأكد من تسجيل الخروج؟')) return;
      // إعادة التهيئة
      currentUser = { username: null, role: 'viewer' };
      document.getElementById('app-shell').style.display = 'none';
      document.getElementById('login-screen').style.display = 'flex';
      document.getElementById('username').value = '';
      document.getElementById('password').value = '';
    }

    function updateAdminVisibility() {
      const isAdmin = currentUser.role === 'admin';
      document.getElementById('hospital-admin-panel').style.display = isAdmin ? 'block' : 'none';
      document.getElementById('phc-admin-panel').style.display = isAdmin ? 'block' : 'none';
      document.getElementById('reports-admin-panel').style.display = isAdmin ? 'block' : 'none';

      document.querySelectorAll('.admin-col').forEach(th => {
        th.style.display = isAdmin ? '' : 'none';
      });
    }

    function switchPage(element) {
      document.querySelectorAll('.sidebar-item').forEach(item => item.classList.remove('active'));
      element.classList.add('active');
      const targetPage = element.getAttribute('data-page');
      document.querySelectorAll('.page').forEach(page => page.classList.remove('active'));
      const page = document.getElementById(targetPage);
      if (page) page.classList.add('active');

      if (targetPage === 'reports-page') {
        updateReportsMetrics();
        renderReports();
      }
      if (targetPage === 'dashboard-page') {
        updateDashboardMetrics();
      }
    }

    function openHospitalProjects(hospitalName) {
      document.getElementById('hospital-name-label').textContent = hospitalName;
      document.querySelectorAll('.page').forEach(page => page.classList.remove('active'));
      document.getElementById('hospital-projects-page').classList.add('active');
      renderHospitalProjects(hospitalName);
    }

    function openPhcProjects(phcName) {
      document.getElementById('phc-name-label').textContent = phcName;
      document.querySelectorAll('.page').forEach(page => page.classList.remove('active'));
      document.getElementById('phc-projects-page').classList.add('active');
      renderPhcProjects(phcName);
    }

    function setLanguage(lang) {
      if (lang === 'ar') {
        document.documentElement.lang = 'ar';
        document.documentElement.dir = 'rtl';
      } else {
        document.documentElement.lang = 'en';
        document.documentElement.dir = 'ltr';
      }
    }

    function saveSettings() {
      alert('تم حفظ الإعدادات بنجاح (عرض تجريبي – لا يتم حفظ البيانات فعليًا).');
    }

    // رسم المستشفيات
    function renderHospitals() {
      const container = document.getElementById('hospitals-list');
      container.innerHTML = '';
      hospitals.forEach(h => {
        const card = document.createElement('div');
        card.className = 'facility-card';
        card.innerHTML = `
          <div class="facility-header">
            <div class="facility-icon">🏥</div>
            <div>
              <div class="facility-name">${h}</div>
              <div class="facility-type">Hospital</div>
              <div class="facility-meta">مشاريع مسجلة: ${(hospitalProjects[h] || []).length}</div>
            </div>
          </div>
          <button class="btn-outline" onclick="openHospitalProjects('${h}')">عرض المشاريع</button>
        `;
        container.appendChild(card);
      });
    }

    // رسم المراكز
    function renderPhcs() {
      const container = document.getElementById('phc-list');
      container.innerHTML = '';
      phcs.forEach(c => {
        const card = document.createElement('div');
        card.className = 'facility-card';
        card.innerHTML = `
          <div class="facility-header">
            <div class="facility-icon">🏩</div>
            <div>
              <div class="facility-name">${c}</div>
              <div class="facility-type">Primary Healthcare Center</div>
              <div class="facility-meta">مشاريع مسجلة: ${(phcProjects[c] || []).length}</div>
            </div>
          </div>
          <button class="btn-outline" onclick="openPhcProjects('${c}')">عرض المشاريع</button>
        `;
        container.appendChild(card);
      });
    }

    // جدول مشاريع المستشفى
    function renderHospitalProjects(hospitalName) {
      const body = document.getElementById('hospital-projects-body');
      body.innerHTML = '';
      const list = hospitalProjects[hospitalName] || [];
      document.getElementById('hospital-projects-count-label').textContent =
        `عدد المشاريع المسجلة: ${list.length}`;
      const isAdmin = currentUser.role === 'admin';

      if (!list.length) {
        const tr = document.createElement('tr');
        const td = document.createElement('td');
        td.colSpan = isAdmin ? 6 : 5;
        td.className = 'empty-text';
        td.textContent = 'لا توجد مشاريع مسجلة لهذا المستشفى (يمكن للمسؤول إضافة مشاريع جديدة).';
        tr.appendChild(td);
        body.appendChild(tr);
        return;
      }

      list.forEach((p, index) => {
        const tr = document.createElement('tr');
        tr.innerHTML = `
          <td>${p.name}</td>
          <td>${p.progress}%</td>
          <td>${renderStatusBadge(p.status)}</td>
          <td>${p.start}</td>
          <td>${p.owner}</td>
        `;
        const tdAdmin = document.createElement('td');
        tdAdmin.style.display = isAdmin ? '' : 'none';
        if (isAdmin) {
          const btn = document.createElement('button');
          btn.className = 'btn-small btn-danger';
          btn.textContent = 'حذف';
          btn.onclick = () => deleteHospitalProject(hospitalName, index);
          tdAdmin.appendChild(btn);
        }
        tr.appendChild(tdAdmin);
        body.appendChild(tr);
      });

      updateDashboardMetrics();
      updateReportsMetrics();
    }

    function renderPhcProjects(phcName) {
      const body = document.getElementById('phc-projects-body');
      body.innerHTML = '';
      const list = phcProjects[phcName] || [];
      document.getElementById('phc-projects-count-label').textContent =
        `عدد المشاريع المسجلة: ${list.length}`;
      const isAdmin = currentUser.role === 'admin';

      if (!list.length) {
        const tr = document.createElement('tr');
        const td = document.createElement('td');
        td.colSpan = isAdmin ? 6 : 5;
        td.className = 'empty-text';
        td.textContent = 'لا توجد مشاريع مسجلة لهذا المركز (يمكن للمسؤول إضافة مشاريع جديدة).';
        tr.appendChild(td);
        body.appendChild(tr);
        return;
      }

      list.forEach((p, index) => {
        const tr = document.createElement('tr');
        tr.innerHTML = `
          <td>${p.name}</td>
          <td>${p.progress}%</td>
          <td>${renderStatusBadge(p.status)}</td>
          <td>${p.start}</td>
          <td>${p.owner}</td>
        `;
        const tdAdmin = document.createElement('td');
        tdAdmin.style.display = isAdmin ? '' : 'none';
        if (isAdmin) {
          const btn = document.createElement('button');
          btn.className = 'btn-small btn-danger';
          btn.textContent = 'حذف';
          btn.onclick = () => deletePhcProject(phcName, index);
          tdAdmin.appendChild(btn);
        }
        tr.appendChild(tdAdmin);
        body.appendChild(tr);
      });

      updateDashboardMetrics();
      updateReportsMetrics();
    }

    function renderStatusBadge(status) {
      if (status === 'completed') {
        return '<span class="status-badge status-completed">Completed</span>';
      } else if (status === 'hold') {
        return '<span class="status-badge status-hold">On Hold</span>';
      } else {
        return '<span class="status-badge status-active">Active</span>';
      }
    }

    // إضافة / حذف مشاريع مستشفى
    function addHospitalProject() {
      if (currentUser.role !== 'admin') return;
      const hospitalName = document.getElementById('hospital-name-label').textContent;
      const name = document.getElementById('hosp-proj-name').value.trim();
      const progress = parseInt(document.getElementById('hosp-proj-progress').value || '0', 10);
      const status = document.getElementById('hosp-proj-status').value;
      const start = document.getElementById('hosp-proj-start').value || '2025-01-01';
      const owner = document.getElementById('hosp-proj-owner').value.trim() || 'Hospital PMO';

      if (!name) {
        alert('الرجاء إدخال اسم المشروع.');
        return;
      }
      hospitalProjects[hospitalName] = hospitalProjects[hospitalName] || [];
      hospitalProjects[hospitalName].push({ name, progress, status, start, owner });

      document.getElementById('hosp-proj-name').value = '';
      document.getElementById('hosp-proj-progress').value = '';
      document.getElementById('hosp-proj-start').value = '';
      document.getElementById('hosp-proj-owner').value = '';

      renderHospitalProjects(hospitalName);
      renderHospitals();
    }

    function deleteHospitalProject(hospitalName, index) {
      if (currentUser.role !== 'admin') return;
      if (!confirm('تأكيد حذف المشروع من قائمة هذا المستشفى؟')) return;
      hospitalProjects[hospitalName].splice(index, 1);
      renderHospitalProjects(hospitalName);
      renderHospitals();
    }

    // إضافة / حذف مشاريع مركز رعاية
    function addPhcProject() {
      if (currentUser.role !== 'admin') return;
      const phcName = document.getElementById('phc-name-label').textContent;
      const name = document.getElementById('phc-proj-name').value.trim();
      const progress = parseInt(document.getElementById('phc-proj-progress').value || '0', 10);
      const status = document.getElementById('phc-proj-status').value;
      const start = document.getElementById('phc-proj-start').value || '2025-01-01';
      const owner = document.getElementById('phc-proj-owner').value.trim() || 'PHC PMO';

      if (!name) {
        alert('الرجاء إدخال اسم المشروع.');
        return;
      }
      phcProjects[phcName] = phcProjects[phcName] || [];
      phcProjects[phcName].push({ name, progress, status, start, owner });

      document.getElementById('phc-proj-name').value = '';
      document.getElementById('phc-proj-progress').value = '';
      document.getElementById('phc-proj-start').value = '';
      document.getElementById('phc-proj-owner').value = '';

      renderPhcProjects(phcName);
      renderPhcs();
    }

    function deletePhcProject(phcName, index) {
      if (currentUser.role !== 'admin') return;
      if (!confirm('تأكيد حذف المشروع من قائمة هذا المركز؟')) return;
      phcProjects[phcName].splice(index, 1);
      renderPhcProjects(phcName);
      renderPhcs();
    }

    // تقارير
    function addReport() {
      if (currentUser.role !== 'admin') return;
      const text = document.getElementById('report-text').value.trim();
      if (!text) {
        alert('الرجاء كتابة نص التقرير.');
        return;
      }
      reports.unshift({
        text,
        author: currentUser.username,
        date: new Date().toLocaleString('ar-SA')
      });
      document.getElementById('report-text').value = '';
      renderReports();
    }

    function renderReports() {
      const container = document.getElementById('reports-list');
      container.innerHTML = '';
      if (!reports.length) {
        const div = document.createElement('div');
        div.className = 'empty-text';
        div.textContent = 'لا توجد تقارير مسجلة حتى الآن. يمكن للمسؤول إضافة تقرير جديد.';
        container.appendChild(div);
        return;
      }
      reports.forEach(r => {
        const card = document.createElement('div');
        card.className = 'report-card';
        card.innerHTML = `
          <div class="report-meta">
            كُتب بواسطة: ${r.author} · التاريخ: ${r.date}
          </div>
          <div class="report-text">${r.text}</div>
        `;
        container.appendChild(card);
      });
    }

    // حساب المؤشرات
    function getAllProjects() {
      let all = [];
      Object.values(hospitalProjects).forEach(list => all = all.concat(list));
      Object.values(phcProjects).forEach(list => all = all.concat(list));
      return all;
    }

    function updateDashboardMetrics() {
      const all = getAllProjects();
      const total = all.length;
      const hospCount = Object.values(hospitalProjects).reduce((sum,l)=>sum+l.length,0);
      const phcCount = Object.values(phcProjects).reduce((sum,l)=>sum+l.length,0);
      const avg = total ? Math.round(all.reduce((s,p)=>s+p.progress,0)/total) : 0;

      document.getElementById('total-projects').textContent = total;
      document.getElementById('hosp-projects-count').textContent = hospCount;
      document.getElementById('phc-projects-count').textContent = phcCount;
      document.getElementById('avg-progress').textContent = avg + '%';

      const bar = document.getElementById('progress-bar-inner');
      bar.style.width = (avg || 1) + '%';
    }

    function updateReportsMetrics() {
      const all = getAllProjects();
      const total = all.length;
      const active = all.filter(p => p.status === 'active').length;
      const completed = all.filter(p => p.status === 'completed').length;
      const avg = total ? Math.round(all.reduce((s,p)=>s+p.progress,0)/total) : 0;

      document.getElementById('reports-total-projects').textContent = total;
      document.getElementById('reports-active-projects').textContent = active;
      document.getElementById('reports-completed-projects').textContent = completed;
      document.getElementById('reports-avg-progress').textContent = avg + '%';
    }

    // تاريخ اليوم في الهيدر
    function setTodayLabel() {
      const now = new Date();
      const opts = { weekday:'long', year:'numeric', month:'long', day:'numeric' };
      document.getElementById('today-label').textContent =
        now.toLocaleDateString('ar-SA', opts);
    }

    // تهيئة أولية
    initData();
    setTodayLabel();
  </script>
</body>
</html>
# tabuk-pmo-dashboard
