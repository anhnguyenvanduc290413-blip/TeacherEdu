<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TeacherEdu - Kho Học Liệu Số & Trò Chơi Tương Tác Cho Giáo Viên</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary-blue: #2563EB;
            --primary-blue-light: #3B82F6;
            --primary-blue-dark: #1D4ED8;
            --bg-color: #EFF5FB;
            --nav-bg: rgba(255, 255, 255, 0.92);
            --text-dark: #1E293B;
            --text-gray: #64748B;
            --white: #ffffff;
            --red: #EF4444;
            --green: #10B981;
            --shadow: 0 4px 20px rgba(37, 99, 235, 0.15);
            --shadow-lg: 0 10px 40px rgba(37, 99, 235, 0.2);
            --gradient-blue: linear-gradient(135deg, #3B82F6 0%, #1D4ED8 50%, #2563EB 100%);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Inter', sans-serif; background: var(--bg-color); color: var(--text-dark); overflow-x: hidden; }

        /* Anti-screenshot overlay */
        .anti-screenshot {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            pointer-events: none; z-index: 999999; opacity: 0; background: #000;
        }
        @media print { .anti-screenshot { opacity: 1 !important; } }

        /* Navigation */
        .navbar {
            position: fixed; top: 0; left: 0; width: 100%; z-index: 1000;
            background: var(--nav-bg); backdrop-filter: blur(12px);
            border-bottom: 1px solid rgba(37, 99, 235, 0.08); transition: all 0.3s ease;
        }
        .navbar-container {
            max-width: 1400px; margin: 0 auto; padding: 0 24px;
            display: flex; align-items: center; justify-content: space-between; height: 72px;
        }
        .logo-section { display: flex; align-items: center; gap: 12px; }
        .logo-section img { width: 48px; height: 48px; object-fit: contain; filter: drop-shadow(0 0 8px rgba(37, 99, 235, 0.4)); }
        .logo-text { font-size: 24px; font-weight: 800; letter-spacing: -0.5px; }
        .logo-text .teacher { color: var(--text-dark); }
        .logo-text .edu { color: var(--primary-blue); }
        .nav-links { display: flex; gap: 32px; list-style: none; }
        .nav-links a { text-decoration: none; color: var(--text-dark); font-weight: 600; font-size: 15px; padding: 8px 0; position: relative; transition: all 0.3s; }
        .nav-links a::after { content: ''; position: absolute; bottom: 0; left: 0; width: 0; height: 2px; background: var(--primary-blue); transition: width 0.3s; }
        .nav-links a:hover, .nav-links a.active { color: var(--primary-blue); }
        .nav-links a:hover::after, .nav-links a.active::after { width: 100%; }
        .user-section { display: flex; align-items: center; gap: 16px; }
        .user-greeting { font-size: 14px; font-weight: 500; }
        .user-greeting .teacher-label { color: var(--primary-blue); font-weight: 700; }
        .user-icon {
            width: 36px; height: 36px; border-radius: 50%; display: flex; align-items: center; justify-content: center;
            cursor: pointer; transition: all 0.3s; border: 2px solid transparent;
        }
        .icon-graduate { background: var(--primary-blue); color: white; }
        .icon-key { border-color: #333; color: #333; background: white; }
        .icon-key:hover { border-color: var(--primary-blue); color: var(--primary-blue); }
        .icon-logout { border-color: #333; color: #333; background: white; }
        .icon-logout:hover { border-color: var(--red); color: var(--red); }

        /* Hero Section */
        .hero-section { padding: 120px 24px 80px; max-width: 1400px; margin: 0 auto; }
        .hero-container { display: grid; grid-template-columns: 1fr 1fr; gap: 60px; align-items: center; }
        .hero-card {
            background: linear-gradient(135deg, #60A5FA 0%, #3B82F6 25%, #2563EB 50%, #1D4ED8 75%, #1E40AF 100%);
            border-radius: 24px; padding: 48px; color: white; box-shadow: var(--shadow-lg);
            border: 1px solid rgba(255,255,255,0.2); position: relative; overflow: hidden;
        }
        .hero-card::before {
            content: ''; position: absolute; top: -50%; right: -20%; width: 400px; height: 400px;
            background: rgba(255,255,255,0.08); border-radius: 50%;
        }
        .hero-card h1 { font-size: 36px; font-weight: 800; line-height: 1.3; margin-bottom: 20px; }
        .hero-card h1 .highlight { color: #BFDBFE; text-decoration: underline; text-decoration-color: #BFDBFE; text-underline-offset: 6px; text-decoration-thickness: 3px; }
        .hero-card p { font-size: 16px; line-height: 1.7; opacity: 0.95; margin-bottom: 32px; }
        .hero-buttons { display: flex; gap: 16px; flex-wrap: wrap; }
        .btn-primary {
            background: white; color: var(--primary-blue); padding: 14px 28px; border-radius: 12px;
            font-weight: 700; font-size: 15px; border: none; cursor: pointer; transition: all 0.3s;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15); text-decoration: none; display: inline-block;
        }
        .btn-primary:hover { transform: translateY(-2px); box-shadow: 0 6px 20px rgba(0,0,0,0.2); }
        .btn-secondary {
            background: rgba(255,255,255,0.15); color: white; padding: 14px 28px; border-radius: 12px;
            font-weight: 700; font-size: 15px; border: 2px solid rgba(255,255,255,0.3); cursor: pointer;
            transition: all 0.3s; text-decoration: none; display: inline-block;
        }
        .btn-secondary:hover { background: rgba(255,255,255,0.25); }
        .hero-image-container { position: relative; border-radius: 24px; overflow: hidden; border: 4px solid white; box-shadow: var(--shadow-lg); }
        .hero-image-container img { width: 100%; height: 400px; object-fit: cover; transition: transform 0.5s ease; }
        .hero-image-container:hover img { transform: scale(1.08); }
        .user-info-bar {
            display: inline-flex; align-items: center; gap: 8px; background: rgba(255,255,255,0.2);
            padding: 10px 20px; border-radius: 50px; margin-top: 16px; backdrop-filter: blur(8px);
        }

        /* Page Sections */
        .page-section { display: none; padding: 100px 24px 60px; max-width: 1400px; margin: 0 auto; min-height: 80vh; }
        .page-section.active { display: block; }
        .section-title { font-size: 32px; font-weight: 800; margin-bottom: 8px; text-align: center; }
        .section-subtitle { text-align: center; color: var(--text-gray); margin-bottom: 40px; font-size: 16px; }

        /* Learning Materials */
        .materials-layout { display: grid; grid-template-columns: 280px 1fr; gap: 32px; }
        .sidebar { background: white; border-radius: 16px; padding: 24px; box-shadow: var(--shadow); height: fit-content; position: sticky; top: 90px; }
        .sidebar-search { width: 100%; padding: 12px 16px; border: 1px solid #E2E8F0; border-radius: 10px; margin-bottom: 20px; font-size: 14px; }
        .sidebar-category { font-weight: 700; font-size: 16px; margin-bottom: 16px; color: var(--text-dark); }
        .category-list { list-style: none; }
        .category-list li { padding: 10px 12px; border-radius: 8px; cursor: pointer; font-size: 14px; transition: all 0.2s; display: flex; justify-content: space-between; }
        .category-list li:hover, .category-list li.active { background: #EFF6FF; color: var(--primary-blue); }
        .category-list .count { background: #EFF6FF; color: var(--primary-blue); padding: 2px 10px; border-radius: 20px; font-size: 12px; font-weight: 600; }
        .products-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 24px; }
        .product-card { background: white; border-radius: 16px; overflow: hidden; box-shadow: var(--shadow); transition: all 0.3s; border: 1px solid #E2E8F0; }
        .product-card:hover { transform: translateY(-4px); box-shadow: var(--shadow-lg); }
        .product-card .product-img { width: 100%; height: 200px; object-fit: cover; position: relative; }
        .product-card .product-badge { position: absolute; top: 12px; left: 12px; background: var(--primary-blue); color: white; padding: 4px 12px; border-radius: 20px; font-size: 12px; font-weight: 600; }
        .product-card .product-body { padding: 20px; }
        .product-card h3 { font-size: 18px; font-weight: 700; margin-bottom: 8px; }
        .product-card p { color: var(--text-gray); font-size: 14px; margin-bottom: 16px; line-height: 1.5; }
        .product-card .product-meta { display: flex; justify-content: space-between; align-items: center; }
        .btn-view { background: var(--primary-blue); color: white; padding: 8px 20px; border-radius: 8px; font-size: 14px; font-weight: 600; text-decoration: none; transition: all 0.3s; border: none; cursor: pointer; }
        .btn-view:hover { background: var(--primary-blue-dark); }

        /* Games Section */
        .games-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(400px, 1fr)); gap: 32px; }
        .game-card { background: white; border-radius: 20px; overflow: hidden; box-shadow: var(--shadow); transition: all 0.3s; border: 1px solid #E2E8F0; }
        .game-card:hover { transform: translateY(-6px); box-shadow: var(--shadow-lg); }
        .game-card img { width: 100%; height: 280px; object-fit: cover; }
        .game-card .game-body { padding: 28px; }
        .game-card h3 { font-size: 22px; font-weight: 800; margin-bottom: 10px; }
        .game-card p { color: var(--text-gray); font-size: 15px; line-height: 1.6; margin-bottom: 20px; }
        .btn-play { display: inline-flex; align-items: center; gap: 8px; background: var(--gradient-blue); color: white; padding: 14px 28px; border-radius: 12px; font-weight: 700; text-decoration: none; transition: all 0.3s; border: none; cursor: pointer; }
        .btn-play:hover { transform: translateY(-2px); box-shadow: 0 8px 24px rgba(37, 99, 235, 0.3); }

        /* PowerPoint Section */
        .admin-only { display: none; }
        .admin-only.visible { display: flex; }
        .ppt-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 32px; }
        .ppt-search { width: 100%; max-width: 400px; padding: 14px 20px; border: 1px solid #E2E8F0; border-radius: 12px; font-size: 15px; margin-bottom: 24px; }
        .upload-modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.6); z-index: 2000; align-items: center; justify-content: center; backdrop-filter: blur(4px); }
        .upload-modal.active { display: flex; }
        .upload-form { background: white; border-radius: 20px; padding: 40px; width: 90%; max-width: 700px; max-height: 90vh; overflow-y: auto; }
        .upload-form h2 { font-size: 24px; margin-bottom: 24px; text-align: center; }
        .upload-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 24px; }
        .upload-image-area { border: 2px dashed #CBD5E1; border-radius: 16px; height: 250px; display: flex; flex-direction: column; align-items: center; justify-content: center; cursor: pointer; transition: all 0.3s; }
        .upload-image-area:hover { border-color: var(--primary-blue); background: #EFF6FF; }
        .upload-image-area img { max-width: 100%; max-height: 100%; border-radius: 12px; }
        .form-group { margin-bottom: 20px; }
        .form-group label { display: block; font-weight: 600; margin-bottom: 8px; font-size: 14px; }
        .form-group input, .form-group textarea { width: 100%; padding: 12px 16px; border: 1px solid #E2E8F0; border-radius: 10px; font-size: 15px; font-family: inherit; }
        .form-group textarea { resize: vertical; min-height: 100px; }
        .upload-actions { display: flex; gap: 16px; justify-content: center; margin-top: 24px; }
        .btn-cancel { background: #F1F5F9; color: var(--text-dark); padding: 12px 24px; border-radius: 10px; font-weight: 600; border: none; cursor: pointer; }
        .btn-submit { background: var(--primary-blue); color: white; padding: 12px 24px; border-radius: 10px; font-weight: 600; border: none; cursor: pointer; }
        .upload-progress { display: none; text-align: center; margin-top: 20px; }
        .upload-progress.active { display: block; }
        .progress-bar { width: 100%; height: 8px; background: #E2E8F0; border-radius: 4px; overflow: hidden; margin: 12px 0; }
        .progress-bar-fill { height: 100%; width: 0%; background: var(--primary-blue); border-radius: 4px; transition: width 0.3s; }
        .btn-load-more { display: block; margin: 40px auto; padding: 14px 40px; background: white; border: 2px solid var(--primary-blue); color: var(--primary-blue); border-radius: 12px; font-weight: 700; cursor: pointer; transition: all 0.3s; }
        .btn-load-more:hover { background: var(--primary-blue); color: white; }

        /* Classroom Management */
        .classroom-tabs { display: flex; gap: 12px; margin-bottom: 32px; flex-wrap: wrap; }
        .classroom-tab { padding: 12px 24px; border-radius: 10px; background: white; border: 1px solid #E2E8F0; cursor: pointer; font-weight: 600; transition: all 0.3s; }
        .classroom-tab.active, .classroom-tab:hover { background: var(--primary-blue); color: white; border-color: var(--primary-blue); }
        .classroom-panel { display: none; background: white; border-radius: 16px; padding: 32px; box-shadow: var(--shadow); }
        .classroom-panel.active { display: block; }
        .classroom-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(150px, 1fr)); gap: 16px; margin-bottom: 24px; }
        .class-item { padding: 16px; border: 2px solid #E2E8F0; border-radius: 12px; text-align: center; cursor: pointer; transition: all 0.3s; font-weight: 600; }
        .class-item:hover, .class-item.active { border-color: var(--primary-blue); background: #EFF6FF; color: var(--primary-blue); }
        .student-table { width: 100%; border-collapse: collapse; margin-top: 20px; }
        .student-table th, .student-table td { padding: 14px; text-align: left; border-bottom: 1px solid #E2E8F0; }
        .student-table th { background: #F8FAFC; font-weight: 700; font-size: 14px; }
        .score-input { width: 70px; padding: 6px; border: 1px solid #E2E8F0; border-radius: 6px; text-align: center; }
        .btn-sm { padding: 6px 12px; border-radius: 6px; font-size: 13px; font-weight: 600; cursor: pointer; border: none; margin: 0 2px; }
        .btn-add { background: var(--green); color: white; }
        .btn-sub { background: var(--red); color: white; }
        .file-upload-area { border: 2px dashed #CBD5E1; border-radius: 16px; padding: 40px; text-align: center; cursor: pointer; transition: all 0.3s; margin-bottom: 20px; }
        .file-upload-area:hover { border-color: var(--primary-blue); background: #EFF6FF; }
        .health-status { display: inline-block; padding: 4px 12px; border-radius: 20px; font-size: 13px; font-weight: 600; }
        .health-good { background: #DCFCE7; color: #166534; }
        .health-warning { background: #FEF3C7; color: #92400E; }
        .health-bad { background: #FEE2E2; color: #991B1B; }

        /* Auth Modal */
        .modal-overlay { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.55); z-index: 3000; align-items: center; justify-content: center; backdrop-filter: blur(6px); }
        .modal-overlay.active { display: flex; }
        .auth-modal { background: white; border-radius: 20px; width: 90%; max-width: 480px; overflow: hidden; box-shadow: 0 25px 60px rgba(0,0,0,0.3); animation: modalSlide 0.4s ease; }
        @keyframes modalSlide { from { opacity: 0; transform: translateY(-30px); } to { opacity: 1; transform: translateY(0); } }
        .auth-header { background: var(--gradient-blue); padding: 32px; text-align: center; color: white; }
        .auth-header h2 { font-size: 28px; font-weight: 800; letter-spacing: 2px; }
        .auth-header p { opacity: 0.9; margin-top: 4px; font-size: 14px; }
        .auth-body { padding: 32px; }
        .auth-form-group { margin-bottom: 20px; position: relative; }
        .auth-form-group i { position: absolute; left: 14px; top: 50%; transform: translateY(-50%); color: var(--text-gray); }
        .auth-form-group input, .auth-form-group select { width: 100%; padding: 14px 14px 14px 44px; border: 1px solid #E2E8F0; border-radius: 12px; font-size: 15px; transition: all 0.3s; }
        .auth-form-group input:focus { border-color: var(--primary-blue); outline: none; box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1); }
        .gender-select { display: flex; gap: 16px; margin-bottom: 20px; }
        .gender-option { flex: 1; padding: 14px; border: 2px solid #E2E8F0; border-radius: 12px; text-align: center; cursor: pointer; transition: all 0.3s; }
        .gender-option:hover, .gender-option.selected { border-color: var(--primary-blue); background: #EFF6FF; color: var(--primary-blue); }
        .gender-option i { font-size: 24px; margin-bottom: 6px; display: block; }
        .face-id-section { text-align: center; padding: 20px; border: 2px dashed #E2E8F0; border-radius: 12px; margin-bottom: 20px; cursor: pointer; transition: all 0.3s; }
        .face-id-section:hover { border-color: var(--primary-blue); background: #EFF6FF; }
        .face-id-section i { font-size: 40px; color: var(--primary-blue); margin-bottom: 8px; }
        .face-id-section p { font-size: 14px; color: var(--text-gray); }
        .face-captured { border-color: var(--green) !important; background: #F0FDF4 !important; }
        .face-captured i { color: var(--green) !important; }
        .btn-auth { width: 100%; padding: 16px; background: var(--gradient-blue); color: white; border: none; border-radius: 12px; font-size: 16px; font-weight: 700; cursor: pointer; transition: all 0.3s; }
        .btn-auth:hover { transform: translateY(-2px); box-shadow: 0 8px 24px rgba(37, 99, 235, 0.3); }
        .auth-footer { text-align: center; padding: 0 32px 24px; font-size: 14px; color: var(--text-gray); }
        .auth-footer a { color: var(--primary-blue); font-weight: 600; cursor: pointer; }
        .forgot-password { text-align: center; margin: 16px 0; font-size: 14px; }
        .forgot-password a { color: var(--primary-blue); font-weight: 600; cursor: pointer; }
        .countdown-timer { font-size: 18px; font-weight: 700; color: var(--primary-blue); text-align: center; margin: 20px 0; }

        /* Face ID Modal */
        .face-modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.8); z-index: 4000; align-items: center; justify-content: center; flex-direction: column; }
        .face-modal.active { display: flex; }
        .face-video-container { width: 400px; height: 300px; background: #1E293B; border-radius: 16px; overflow: hidden; position: relative; margin-bottom: 20px; }
        .face-video-container video { width: 100%; height: 100%; object-fit: cover; }
        .face-overlay { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); width: 200px; height: 200px; border: 3px dashed rgba(255,255,255,0.5); border-radius: 50%; }
        .face-scan-line { position: absolute; top: 0; left: 0; width: 100%; height: 2px; background: var(--primary-blue); animation: scan 2s linear infinite; box-shadow: 0 0 10px var(--primary-blue); }
        @keyframes scan { 0% { top: 0; } 50% { top: 100%; } 100% { top: 0; } }
        .btn-face-capture { padding: 14px 40px; background: var(--primary-blue); color: white; border: none; border-radius: 12px; font-size: 16px; font-weight: 700; cursor: pointer; }

        /* Notification */
        .notification-bell { position: fixed; bottom: 30px; right: 30px; width: 56px; height: 56px; background: white; border-radius: 50%; box-shadow: 0 4px 20px rgba(0,0,0,0.15); display: flex; align-items: center; justify-content: center; cursor: pointer; z-index: 1500; transition: all 0.3s; border: 2px solid #E2E8F0; }
        .notification-bell:hover { transform: scale(1.1); box-shadow: 0 6px 24px rgba(0,0,0,0.2); }
        .notification-bell img { width: 28px; height: 28px; }
        .notification-badge { position: absolute; top: -4px; right: -4px; background: var(--red); color: white; width: 22px; height: 22px; border-radius: 50%; font-size: 12px; font-weight: 700; display: flex; align-items: center; justify-content: center; }
        .notification-panel { display: none; position: fixed; bottom: 100px; right: 30px; width: 360px; max-height: 500px; background: white; border-radius: 16px; box-shadow: 0 10px 40px rgba(0,0,0,0.2); z-index: 1500; overflow: hidden; }
        .notification-panel.active { display: block; }
        .notification-header { padding: 16px 20px; border-bottom: 1px solid #E2E8F0; display: flex; justify-content: space-between; align-items: center; }
        .notification-header h3 { font-size: 16px; font-weight: 700; }
        .notification-list { max-height: 400px; overflow-y: auto; }
        .notification-item { padding: 16px 20px; border-bottom: 1px solid #F1F5F9; cursor: pointer; transition: all 0.2s; }
        .notification-item:hover { background: #F8FAFC; }
        .notification-item.unread { border-left: 3px solid var(--primary-blue); }
        .notification-item .noti-title { font-weight: 600; font-size: 14px; margin-bottom: 4px; }
        .notification-item .noti-time { font-size: 12px; color: var(--text-gray); }
        .notification-item .noti-body { font-size: 13px; color: var(--text-gray); margin-top: 4px; }
        .admin-noti-input { padding: 16px 20px; border-top: 1px solid #E2E8F0; display: flex; gap: 8px; }
        .admin-noti-input input { flex: 1; padding: 10px 14px; border: 1px solid #E2E8F0; border-radius: 8px; font-size: 14px; }
        .admin-noti-input button { padding: 10px 16px; background: var(--primary-blue); color: white; border: none; border-radius: 8px; font-weight: 600; cursor: pointer; }

        /* Toast Notification */
        .toast-container { position: fixed; top: 90px; right: 20px; z-index: 5000; display: flex; flex-direction: column; gap: 10px; }
        .toast { background: white; padding: 16px 20px; border-radius: 12px; box-shadow: 0 10px 40px rgba(0,0,0,0.15); display: flex; align-items: center; gap: 12px; animation: toastSlide 0.4s ease; min-width: 300px; border-left: 4px solid var(--primary-blue); }
        @keyframes toastSlide { from { transform: translateX(100%); opacity: 0; } to { transform: translateX(0); opacity: 1; } }
        .toast.success { border-left-color: var(--green); }
        .toast.error { border-left-color: var(--red); }
        .toast i { font-size: 20px; }

        /* Footer */
        .footer { background: var(--text-dark); color: white; padding: 60px 24px 30px; margin-top: 60px; }
        .footer-container { max-width: 1400px; margin: 0 auto; display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 40px; }
        .footer-section h4 { font-size: 18px; font-weight: 700; margin-bottom: 20px; color: white; }
        .footer-section p, .footer-section a { color: #94A3B8; font-size: 14px; line-height: 1.8; text-decoration: none; display: block; transition: all 0.3s; }
        .footer-section a:hover { color: white; }
        .footer-bottom { text-align: center; padding-top: 30px; margin-top: 30px; border-top: 1px solid #334155; color: #64748B; font-size: 14px; }
        .footer-contact { display: flex; align-items: center; gap: 10px; margin-bottom: 10px; }
        .footer-contact i { color: var(--primary-blue-light); width: 20px; }
        .social-links { display: flex; gap: 12px; margin-top: 16px; }
        .social-links a { width: 40px; height: 40px; border-radius: 50%; background: #334155; display: flex; align-items: center; justify-content: center; transition: all 0.3s; }
        .social-links a:hover { background: var(--primary-blue); }

        /* Responsive */
        @media (max-width: 1024px) { .hero-container { grid-template-columns: 1fr; } .materials-layout { grid-template-columns: 1fr; } .upload-grid { grid-template-columns: 1fr; } }
        @media (max-width: 768px) { .nav-links { display: none; } .navbar-container { padding: 0 16px; } .hero-section { padding: 100px 16px 40px; } .hero-card h1 { font-size: 26px; } .games-grid { grid-template-columns: 1fr; } }

        /* Mobile Menu */
        .mobile-menu-btn { display: none; font-size: 24px; cursor: pointer; }
        @media (max-width: 768px) { .mobile-menu-btn { display: block; } }

        /* Password change modal */
        .password-modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.55); z-index: 3000; align-items: center; justify-content: center; backdrop-filter: blur(6px); }
        .password-modal.active { display: flex; }
    </style>
</head>
<body>
    <!-- Anti-screenshot protection overlay -->
    <div class="anti-screenshot" id="antiScreenshot"></div>

    <!-- Toast Container -->
    <div class="toast-container" id="toastContainer"></div>

    <!-- Navigation -->
    <nav class="navbar" id="navbar">
        <div class="navbar-container">
            <div class="logo-section">
                <img src="https://cdn.oreateai.com/aiimage/upload/da198c2288644ee130284874/b90bb0d9f9e997770a0c3f0b5e8bc16b.png" alt="TeacherEdu Logo">
                <div class="logo-text"><span class="teacher">Teacher</span><span class="edu">Edu</span></div>
            </div>
            <ul class="nav-links" id="navLinks">
                <li><a href="#" class="active" data-page="home">Trang Chủ</a></li>
                <li><a href="#" data-page="games">Trò Chơi</a></li>
                <li><a href="#" data-page="materials">Học Liệu Số</a></li>
                <li><a href="#" data-page="powerpoint">PowerPoint</a></li>
                <li><a href="#" data-page="classroom">Quản Lý Lớp Học</a></li>
            </ul>
            <div class="user-section" id="userSection">
                <div class="user-greeting" id="userGreeting" style="display:none;">
                    <span class="teacher-label">Cô Thầy</span> <span id="userName">ducanh</span>
                </div>
                <div class="user-icon icon-graduate" id="userIcon" style="display:none;" title="Hồ sơ"><i class="fas fa-user-graduate"></i></div>
                <div class="user-icon icon-key" id="changePassBtn" style="display:none;" title="Đổi mật khẩu / Face ID"><i class="fas fa-key"></i></div>
                <div class="user-icon icon-logout" id="logoutBtn" style="display:none;" title="Đăng xuất"><i class="fas fa-sign-out-alt"></i></div>
                <button class="btn-primary" id="loginNavBtn" style="padding: 10px 20px; font-size: 14px;">Đăng nhập</button>
            </div>
            <div class="mobile-menu-btn" id="mobileMenuBtn"><i class="fas fa-bars"></i></div>
        </div>
    </nav>

    <!-- Home Page -->
    <section class="page-section active" id="page-home">
        <div class="hero-section">
            <div class="hero-container">
                <div class="hero-card">
                    <h1>Kho học liệu số và trò chơi tương tác cho <span class="highlight">Giáo viên</span></h1>
                    <p>Cung cấp kho học liệu số trực quan, sinh động kết hợp với các trò học tập tương tác hấp dẫn. Giúp Học Sinh tự tin chinh phục tri thức cùng công nghệ giáo dục hiện đại và trực quan nhất hiện nay.</p>
                    <div class="hero-buttons">
                        <a href="#" class="btn-primary" id="btnExplore">Khám phá học liệu</a>
                        <a href="#" class="btn-secondary" id="btnPlay">Trò Chơi</a>
                    </div>
                    <div class="user-info-bar" id="userInfoBar" style="display:none;">
                        <i class="fas fa-user"></i>
                        <span id="userInfoName">Chào mừng, ducanh</span>
                    </div>
                </div>
                <div class="hero-image-container">
                    <img src="https://cdn.oreateai.com/aiimage/upload/da198c2288644ee130284874/b5494b3296afabdb2903876c3c547b08.png" alt="Teacher with students">
                </div>
            </div>
        </div>
    </section>

    <!-- Games Page -->
    <section class="page-section" id="page-games">
        <div style="max-width: 1200px; margin: 0 auto;">
            <h2 class="section-title">Trò Chơi Học Tập</h2>
            <p class="section-subtitle">Các trò chơi tương tác giúp học sinh học tập hiệu quả hơn</p>
            <div class="games-grid">
                <div class="game-card">
                    <img src="https://cdn.oreateai.com/aiimage/upload/da198c2288644ee130284874/614bb26f7c1cd46b1ed29da82a7c4c56.png" alt="Trò chơi phân chia động vật">
                    <div class="game-body">
                        <h3>Trò chơi phân chia động vật</h3>
                        <p>Trò chơi giúp học sinh phân loại và nhận biết các loài động vật theo đặc điểm sinh học, môi trường sống và đặc tính riêng. Thông qua hình ảnh sinh động và tương tác trực quan, học sinh sẽ dễ dàng nắm bắt kiến thức về thế giới động vật phong phú.</p>
                        <a href="https://anhducaanhduc-sudo.github.io/phanchiadongvat/" target="_blank" class="btn-play"><i class="fas fa-play"></i> Chơi ngay</a>
                    </div>
                </div>
                <div class="game-card">
                    <img src="https://cdn.oreateai.com/aiimage/upload/da198c2288644ee130284874/452ecd9c6414a3e2ac82f59775d596b6.png" alt="Trò chơi xây những ngôi nhà">
                    <div class="game-body">
                        <h3>Trò chơi xây những ngôi nhà</h3>
                        <p>Trò chơi kích thích sự sáng tạo và tư duy logic của học sinh thông qua việc xây dựng các ngôi nhà từ những vật liệu khác nhau. Học sinh sẽ học được cách lập kế hoạch, phân bổ nguồn lực và phát triển kỹ năng giải quyết vấn đề trong môi trường học tập thú vị.</p>
                        <a href="https://anhducaanhduc-sudo.github.io/xaydungnha/" target="_blank" class="btn-play"><i class="fas fa-play"></i> Chơi ngay</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Learning Materials Page -->
    <section class="page-section" id="page-materials">
        <div class="materials-layout">
            <aside class="sidebar">
                <input type="text" class="sidebar-search" id="materialSearch" placeholder="Tìm kiếm học liệu...">
                <div class="sidebar-category">Tự nhiên & Xã hội / Khoa học</div>
                <ul class="category-list" id="categoryList">
                    <li class="active" data-category="all"><span>Tất cả chủ đề</span><span class="count">65</span></li>
                    <li data-category="matter"><span>Chất và năng lượng</span><span class="count">28</span></li>
                    <li data-category="plants"><span>Thực vật và động vật</span><span class="count">12</span></li>
                    <li data-category="fungi"><span>Nấm</span><span class="count">4</span></li>
                    <li data-category="bacteria"><span>Vi khuẩn</span><span class="count">3</span></li>
                    <li data-category="health"><span>Con người và sức khoẻ</span><span class="count">5</span></li>
                    <li data-category="environment"><span>Sinh vật và môi trường</span><span class="count">1</span></li>
                    <li data-category="earth"><span>Trái đất và bầu trời</span><span class="count">7</span></li>
                    <li data-category="community"><span>Cộng đồng địa phương</span><span class="count">9</span></li>
                </ul>
            </aside>
            <div>
                <div class="products-grid" id="productsGrid"></div>
            </div>
        </div>
    </section>

    <!-- PowerPoint Page -->
    <section class="page-section" id="page-powerpoint">
        <div style="max-width: 1200px; margin: 0 auto;">
            <div class="ppt-header">
                <h2 class="section-title" style="text-align:left; margin:0;">Kho PowerPoint Giảng Dạy</h2>
                <button class="btn-primary admin-only" id="btnUploadPPT">+ Đăng sản phẩm</button>
            </div>
            <input type="text" class="ppt-search" id="pptSearch" placeholder="Tìm kiếm PowerPoint...">
            <div class="products-grid" id="pptGrid"></div>
            <button class="btn-load-more" id="btnLoadMore" style="display:none;">Xem thêm</button>
        </div>
    </section>

    <!-- Classroom Management Page -->
    <section class="page-section" id="page-classroom">
        <div style="max-width: 1200px; margin: 0 auto;">
            <h2 class="section-title">Quản Lý Lớp Học</h2>
            <p class="section-subtitle">Công cụ quản lý lớp học toàn diện dành cho giáo viên</p>
            <div class="classroom-tabs">
                <div class="classroom-tab active" data-tab="classes">Lớp học</div>
                <div class="classroom-tab" data-tab="grades">Khối</div>
                <div class="classroom-tab" data-tab="scores">Điểm số</div>
                <div class="classroom-tab" data-tab="health">Sức khỏe</div>
            </div>
            <div class="classroom-panel active" id="panel-classes">
                <h3 style="margin-bottom: 16px;">Chọn lớp</h3>
                <div class="classroom-grid" id="classGrid"></div>
                <div id="classStudents" style="margin-top: 24px;"></div>
            </div>
            <div class="classroom-panel" id="panel-grades">
                <h3 style="margin-bottom: 16px;">Chọn khối</h3>
                <div class="classroom-grid" id="gradeGrid"></div>
            </div>
            <div class="classroom-panel" id="panel-scores">
                <h3 style="margin-bottom: 16px;">Quản lý điểm số</h3>
                <div id="scoreTableContainer"></div>
            </div>
            <div class="classroom-panel" id="panel-health">
                <h3 style="margin-bottom: 16px;">Theo dõi sức khỏe học sinh</h3>
                <div class="file-upload-area" id="healthFileUpload">
                    <i class="fas fa-cloud-upload-alt" style="font-size: 40px; color: var(--primary-blue); margin-bottom: 12px;"></i>
                    <p style="font-weight: 600;">Kéo thả hoặc nhấn để tải file danh sách học sinh</p>
                    <p style="font-size: 13px; color: var(--text-gray); margin-top: 8px;">Hỗ trợ: .xlsx, .csv, .txt</p>
                    <input type="file" id="healthFileInput" accept=".xlsx,.csv,.txt" style="display:none;">
                </div>
                <div id="healthTableContainer"></div>
            </div>
        </div>
    </section>

    <!-- Upload Product Modal -->
    <div class="upload-modal" id="uploadModal">
        <div class="upload-form">
            <h2>Đăng Sản Phẩm PowerPoint</h2>
            <div class="upload-grid">
                <div class="upload-image-area" id="uploadImageArea">
                    <i class="fas fa-image" style="font-size: 48px; color: #CBD5E1; margin-bottom: 12px;"></i>
                    <p style="color: var(--text-gray);">Nhấn để chọn ảnh</p>
                    <input type="file" id="productImage" accept="image/*" style="display:none;">
                </div>
                <div>
                    <div class="form-group">
                        <label>Tên sản phẩm</label>
                        <input type="text" id="productName" placeholder="Nhập tên sản phẩm">
                    </div>
                    <div class="form-group">
                        <label>Mô tả</label>
                        <textarea id="productDesc" placeholder="Nhập mô tả sản phẩm"></textarea>
                    </div>
                    <div class="form-group">
                        <label>Đường liên kết (Link tải)</label>
                        <input type="url" id="productLink" placeholder="https://...">
                    </div>
                </div>
            </div>
            <div class="upload-progress" id="uploadProgress">
                <p style="margin-bottom: 8px;">Đang đăng sản phẩm...</p>
                <div class="progress-bar"><div class="progress-bar-fill" id="progressBarFill"></div></div>
                <p style="font-size: 13px; color: var(--text-gray); margin-top: 8px;">Vui lòng đợi 2 phút...</p>
            </div>
            <div class="upload-actions" id="uploadActions">
                <button class="btn-cancel" id="btnCancelUpload">Hủy</button>
                <button class="btn-submit" id="btnSubmitUpload">Đăng sản phẩm</button>
            </div>
        </div>
    </div>

    <!-- Auth Modal (Register/Login) -->
    <div class="modal-overlay" id="authModal">
        <div class="auth-modal" id="authModalContent">
            <!-- Register Form -->
            <div id="registerForm">
                <div class="auth-header">
                    <h2>TEACHEREDU</h2>
                    <p>Đăng ký tài khoản mới</p>
                </div>
                <div class="auth-body">
                    <div class="auth-form-group">
                        <i class="fas fa-user"></i>
                        <input type="text" id="regName" placeholder="Họ và tên">
                    </div>
                    <div class="auth-form-group">
                        <i class="fas fa-envelope"></i>
                        <input type="email" id="regEmail" placeholder="Email">
                    </div>
                    <div class="auth-form-group">
                        <i class="fas fa-phone"></i>
                        <input type="tel" id="regPhone" placeholder="Số điện thoại (bắt đầu bằng 0, 10 số)">
                    </div>
                    <div class="auth-form-group">
                        <i class="fas fa-lock"></i>
                        <input type="password" id="regPassword" placeholder="Mật khẩu">
                    </div>
                    <div class="gender-select">
                        <div class="gender-option" data-gender="male" onclick="selectGender('male')">
                            <i class="fas fa-mars"></i>
                            <span>Nam</span>
                        </div>
                        <div class="gender-option" data-gender="female" onclick="selectGender('female')">
                            <i class="fas fa-venus"></i>
                            <span>Nữ</span>
                        </div>
                    </div>
                    <div class="face-id-section" id="regFaceId" onclick="openFaceModal('register')">
                        <i class="fas fa-camera"></i>
                        <p>Quét Face ID để bảo mật tài khoản</p>
                    </div>
                    <button class="btn-auth" id="btnRegister">Hoàn tác đăng ký</button>
                </div>
                <div class="auth-footer">
                    Đã có tài khoản thành viên? <a onclick="switchAuth('login')">Đăng nhập</a>
                </div>
            </div>
            <!-- Login Form -->
            <div id="loginForm" style="display:none;">
                <div class="auth-header">
                    <h2>TEACHEREDU</h2>
                    <p>Đăng nhập vào tài khoản</p>
                </div>
                <div class="auth-body">
                    <div class="auth-form-group">
                        <i class="fas fa-envelope"></i>
                        <input type="email" id="loginEmail" placeholder="Email">
                    </div>
                    <div class="auth-form-group">
                        <i class="fas fa-lock"></i>
                        <input type="password" id="loginPassword" placeholder="Mật khẩu">
                    </div>
                    <div class="face-id-section" id="loginFaceId" onclick="openFaceModal('login')">
                        <i class="fas fa-camera"></i>
                        <p>Đăng nhập bằng Face ID</p>
                    </div>
                    <div class="forgot-password">
                        <a onclick="showForgotPassword()">Quên mật khẩu?</a>
                    </div>
                    <button class="btn-auth" id="btnLogin">Đăng nhập</button>
                </div>
                <div class="auth-footer">
                    Chưa có tài khoản? <a onclick="switchAuth('register')">Đăng ký ngay miễn phí</a>
                </div>
            </div>
            <!-- Forgot Password Form -->
            <div id="forgotForm" style="display:none;">
                <div class="auth-header">
                    <h2>TEACHEREDU</h2>
                    <p>Khôi phục mật khẩu</p>
                </div>
                <div class="auth-body">
                    <div class="auth-form-group">
                        <i class="fas fa-envelope"></i>
                        <input type="email" id="forgotEmail" placeholder="Nhập email đã đăng ký">
                    </div>
                    <div class="countdown-timer" id="countdownTimer" style="display:none;"></div>
                    <button class="btn-auth" id="btnForgot">Gửi yêu cầu</button>
                </div>
                <div class="auth-footer">
                    <a onclick="switchAuth('login')">Quay lại đăng nhập</a>
                </div>
            </div>
            <!-- Reset Password Form -->
            <div id="resetForm" style="display:none;">
                <div class="auth-header">
                    <h2>TEACHEREDU</h2>
                    <p>Đặt lại mật khẩu</p>
                </div>
                <div class="auth-body">
                    <div class="face-id-section" id="resetFaceId" onclick="openFaceModal('reset')">
                        <i class="fas fa-camera"></i>
                        <p>Quét khuôn mặt để xác thực</p>
                    </div>
                    <div class="auth-form-group">
                        <i class="fas fa-lock"></i>
                        <input type="password" id="newPassword" placeholder="Mật khẩu mới">
                    </div>
                    <button class="btn-auth" id="btnReset">Đổi mật khẩu</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Password Change Modal -->
    <div class="password-modal" id="passwordModal">
        <div class="auth-modal">
            <div class="auth-header">
                <h2>TEACHEREDU</h2>
                <p>Đổi mật khẩu / Cập nhật Face ID</p>
            </div>
            <div class="auth-body">
                <div class="auth-form-group">
                    <i class="fas fa-lock"></i>
                    <input type="password" id="currentPassword" placeholder="Mật khẩu hiện tại">
                </div>
                <div class="auth-form-group">
                    <i class="fas fa-lock"></i>
                    <input type="password" id="newPassChange" placeholder="Mật khẩu mới">
                </div>
                <div class="face-id-section" id="changeFaceId" onclick="openFaceModal('change')">
                    <i class="fas fa-camera"></i>
                    <p>Cập nhật Face ID mới</p>
                </div>
                <button class="btn-auth" id="btnChangePassword">Cập nhật</button>
                <button class="btn-cancel" id="btnCancelChange" style="width:100%; margin-top:12px;">Hủy</button>
            </div>
        </div>
    </div>

    <!-- Face ID Modal -->
    <div class="face-modal" id="faceModal">
        <div class="face-video-container">
            <video id="faceVideo" autoplay playsinline></video>
            <div class="face-overlay">
                <div class="face-scan-line"></div>
            </div>
        </div>
        <button class="btn-face-capture" id="btnCaptureFace">Quét khuôn mặt</button>
        <p style="color: white; margin-top: 12px; font-size: 14px;">Vui lòng đưa khuôn mặt vào khung hình</p>
        <button style="margin-top: 20px; padding: 10px 30px; background: rgba(255,255,255,0.2); color: white; border: none; border-radius: 8px; cursor: pointer;" onclick="closeFaceModal()">Hủy</button>
    </div>

    <!-- Notification Bell -->
    <div class="notification-bell" id="notificationBell">
        <img src="https://cdn.oreateai.com/aiimage/upload/da198c2288644ee130284874/15e9da046987b6d8597ca623712147be.png" alt="Thông báo">
        <div class="notification-badge" id="notiBadge" style="display:none;">0</div>
    </div>
    <div class="notification-panel" id="notificationPanel">
        <div class="notification-header">
            <h3>Thông báo</h3>
            <span style="font-size: 12px; color: var(--text-gray); cursor: pointer;" onclick="markAllRead()">Đánh dấu đã đọc</span>
        </div>
        <div class="notification-list" id="notificationList"></div>
        <div class="admin-noti-input" id="adminNotiInput" style="display:none;">
            <input type="text" id="adminNotiText" placeholder="Gửi thông báo đến tất cả...">
            <button onclick="sendAdminNotification()">Gửi</button>
        </div>
    </div>

    <!-- Footer -->
    <footer class="footer" id="footer">
        <div class="footer-container">
            <div class="footer-section">
                <h4><i class="fas fa-graduation-cap" style="margin-right: 8px; color: var(--primary-blue-light);"></i>TeacherEdu</h4>
                <p>Nền tảng học liệu số và trò chơi tương tác hàng đầu dành cho giáo viên tiểu học. Chúng tôi cam kết mang đến công cụ giảng dạy hiện đại, trực quan và hiệu quả nhất.</p>
                <div class="social-links">
                    <a href="#"><i class="fab fa-facebook-f"></i></a>
                    <a href="#"><i class="fab fa-youtube"></i></a>
                    <a href="#"><i class="fab fa-tiktok"></i></a>
                    <a href="#"><i class="fab fa-zalo"></i></a>
                </div>
            </div>
            <div class="footer-section">
                <h4>Liên kết nhanh</h4>
                <a href="#" onclick="navigateTo('home')">Trang Chủ</a>
                <a href="#" onclick="navigateTo('games')">Trò Chơi</a>
                <a href="#" onclick="navigateTo('materials')">Học Liệu Số</a>
                <a href="#" onclick="navigateTo('powerpoint')">PowerPoint</a>
                <a href="#" onclick="navigateTo('classroom')">Quản Lý Lớp Học</a>
            </div>
            <div class="footer-section">
                <h4>Hỗ trợ</h4>
                <a href="#" onclick="showSupport('guide')">Hướng dẫn sử dụng</a>
                <a href="#" onclick="showSupport('faq')">Câu hỏi thường gặp</a>
                <a href="#" onclick="showSupport('terms')">Điều khoản sử dụng</a>
                <a href="#" onclick="showSupport('privacy')">Chính sách bảo mật</a>
                <a href="#" onclick="showSupport('contact')">Liên hệ hỗ trợ</a>
            </div>
            <div class="footer-section">
                <h4>Thông tin liên hệ</h4>
                <div class="footer-contact"><i class="fas fa-phone"></i><span>0969 283 163</span></div>
                <div class="footer-contact"><i class="fas fa-envelope"></i><span>dinhgiassd@gmail.com</span></div>
                <div class="footer-contact"><i class="fas fa-map-marker-alt"></i><span>Việt Nam</span></div>
                <div class="footer-contact"><i class="fas fa-clock"></i><span>Hỗ trợ 24/7</span></div>
            </div>
        </div>
        <div class="footer-bottom">
            <p>© 2025 TeacherEdu. Tất cả quyền được bảo lưu. | Thiết kế bởi TeacherEdu Team</p>
        </div>
    </footer>

    <script>
    // ============================
    // DATA & STATE MANAGEMENT
    // ============================
    const ADMIN_EMAIL = 'tueducation2025@gmail.com';
    const ADMIN_PASSWORD = 'nguyenvanducanh290413';
    const ADMIN_EMAIL2 = 'dinhgiassd@gmail.com';

    let currentUser = null;
    let isAdmin = false;
    let selectedGender = null;
    let faceAction = null;
    let faceData = null;
    let countdownInterval = null;
    let pptProducts = [];
    let displayedPptCount = 10;
    let notifications = [];
    let currentCategory = 'all';
    let currentClass = null;

    // Default learning materials
    const defaultMaterials = [
        { id: 1, title: 'Chất rắn, chất lỏng, chất khí', desc: 'Học liệu tương tác về các trạng thái của chất', category: 'matter', image: 'https://images.unsplash.com/photo-1532094349884-543bc11b234d?w=400', link: 'https://www.nationalgeographic.com/' },
        { id: 2, title: 'Năng lượng ánh sáng', desc: 'Khám phá năng lượng ánh sáng và ứng dụng', category: 'matter', image: 'https://images.unsplash.com/photo-1507400492013-162706d8f05d?w=400', link: 'https://www.nasa.gov/' },
        { id: 3, title: 'Cây xanh quanh em', desc: 'Tìm hiểu thế giới thực vật đa dạng', category: 'plants', image: 'https://images.unsplash.com/photo-1441974231531-c6227db76b6e?w=400', link: 'https://www.britannica.com/plant' },
        { id: 4, title: 'Động vật hoang dã', desc: 'Khám phá các loài động vật trong tự nhiên', category: 'plants', image: 'https://images.unsplash.com/photo-1474511320723-9a56873571b7?w=400', link: 'https://www.nationalgeographic.com/animals/' },
        { id: 5, title: 'Nấm trong tự nhiên', desc: 'Tìm hiểu về thế giới nấm phong phú', category: 'fungi', image: 'https://images.unsplash.com/photo-1543286386-2e659306cd6c?w=400', link: 'https://www.fungi.com/' },
        { id: 6, title: 'Vi khuẩn có ích', desc: 'Vi khuẩn và vai trò trong đời sống', category: 'bacteria', image: 'https://images.unsplash.com/photo-1576086213369-97a306d36557?w=400', link: 'https://www.cdc.gov/' },
        { id: 7, title: 'Cơ thể người', desc: 'Cấu tạo và chức năng của cơ thể', category: 'health', image: 'https://images.unsplash.com/photo-1559757175-5700dde675bc?w=400', link: 'https://www.khanacademy.org/science/human-biology' },
        { id: 8, title: 'Dinh dưỡng hợp lý', desc: 'Hướng dẫn ăn uống khoa học', category: 'health', image: 'https://images.unsplash.com/photo-1490645935967-10de6ba17061?w=400', link: 'https://www.who.int/health-topics/nutrition' },
        { id: 9, title: 'Môi trường sống', desc: 'Bảo vệ môi trường xanh sạch đẹp', category: 'environment', image: 'https://images.unsplash.com/photo-1441974231531-c6227db76b6e?w=400', link: 'https://www.unep.org/' },
        { id: 10, title: 'Hệ Mặt Trời', desc: 'Khám phá các hành tinh trong hệ Mặt Trời', category: 'earth', image: 'https://images.unsplash.com/photo-1446776811953-b23d57bd21aa?w=400', link: 'https://solarsystem.nasa.gov/' },
        { id: 11, title: 'Trái đất của chúng ta', desc: 'Tìm hiểu về hành tinh xanh', category: 'earth', image: 'https://images.unsplash.com/photo-1614730321146-b6fa6a46bcb4?w=400', link: 'https://www.nationalgeographic.com/earth/' },
        { id: 12, title: 'Cộng đồng xung quanh', desc: 'Các nghề trong cộng đồng', category: 'community', image: 'https://images.unsplash.com/photo-1511632765486-a01980e01a18?w=400', link: 'https://www.unicef.org/' },
        { id: 13, title: 'Ngày và đêm', desc: 'Hiện tượng luân phiên ngày đêm', category: 'earth', image: 'https://images.unsplash.com/photo-1532978379173-523e16f371f2?w=400', link: 'https://www.timeanddate.com/' },
        { id: 14, title: 'Nước và cuộc sống', desc: 'Vai trò của nước đối với sự sống', category: 'matter', image: 'https://images.unsplash.com/photo-1495573542882-645e1987f4a0?w=400', link: 'https://www.water.org/' },
        { id: 15, title: 'Các loài chim', desc: 'Đa dạng loài chim Việt Nam', category: 'plants', image: 'https://images.unsplash.com/photo-1444464666168-49d633b86797?w=400', link: 'https://www.birdlife.org/' }
    ];

    const classes = ['1A', '1B', '1C', '2A', '2B', '2C', '3A', '3B', '3C', '4A', '4B', '4C', '5A', '5B', '5C'];
    const grades = ['Khối 1', 'Khối 2', 'Khối 3', 'Khối 4', 'Khối 5'];
    const students = [
        { name: 'Nguyễn Văn A', class: '5A', scores: { oral: 8, test15: 7, test1: 8.5 }, health: 'good' },
        { name: 'Trần Thị B', class: '5A', scores: { oral: 9, test15: 8, test1: 9 }, health: 'good' },
        { name: 'Lê Văn C', class: '5A', scores: { oral: 7, test15: 6, test1: 7.5 }, health: 'warning' },
        { name: 'Phạm Thị D', class: '5A', scores: { oral: 10, test15: 9, test1: 9.5 }, health: 'good' },
        { name: 'Hoàng Văn E', class: '5A', scores: { oral: 6, test15: 7, test1: 6.5 }, health: 'bad' },
    ];

    // ============================
    // INITIALIZATION
    // ============================
    document.addEventListener('DOMContentLoaded', function() {
        loadUserData();
        loadPptProducts();
        loadNotifications();
        initMaterials();
        initClassroom();
        initNav();
        initAuth();
        initUpload();
        initNotification();
        initAntiScreenshot();
        initFaceModal();
        initPasswordChange();
    });

    function loadUserData() {
        const saved = localStorage.getItem('teacheredu_user');
        if (saved) {
            currentUser = JSON.parse(saved);
            isAdmin = (currentUser.email === ADMIN_EMAIL || currentUser.email === ADMIN_EMAIL2);
            updateUIForUser();
        } else {
            showAuthModal();
        }
    }

    function loadPptProducts() {
        const saved = localStorage.getItem('teacheredu_ppt');
        if (saved) {
            pptProducts = JSON.parse(saved);
        }
    }

    function loadNotifications() {
        const saved = localStorage.getItem('teacheredu_noti');
        if (saved) {
            notifications = JSON.parse(saved);
        }
        updateNotiBadge();
    }

    // ============================
    // NAVIGATION
    // ============================
    function initNav() {
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.addEventListener('click', e => {
                e.preventDefault();
                const page = link.dataset.page;
                navigateTo(page);
                document.querySelectorAll('.nav-links a').forEach(l => l.classList.remove('active'));
                link.classList.add('active');
            });
        });
        document.getElementById('btnExplore').addEventListener('click', e => { e.preventDefault(); navigateTo('materials'); updateNavActive('materials'); });
        document.getElementById('btnPlay').addEventListener('click', e => { e.preventDefault(); navigateTo('games'); updateNavActive('games'); });
        document.getElementById('logoutBtn').addEventListener('click', logout);
        document.getElementById('loginNavBtn').addEventListener('click', showAuthModal);
        document.getElementById('changePassBtn').addEventListener('click', () => { document.getElementById('passwordModal').classList.add('active'); });
    }

    function navigateTo(page) {
        document.querySelectorAll('.page-section').forEach(s => s.classList.remove('active'));
        document.getElementById('page-' + page).classList.add('active');
        window.scrollTo(0, 0);
    }

    function updateNavActive(page) {
        document.querySelectorAll('.nav-links a').forEach(l => {
            l.classList.toggle('active', l.dataset.page === page);
        });
    }

    function updateUIForUser() {
        if (!currentUser) return;
        document.getElementById('loginNavBtn').style.display = 'none';
        document.getElementById('userGreeting').style.display = 'block';
        document.getElementById('userIcon').style.display = 'flex';
        document.getElementById('changePassBtn').style.display = 'flex';
        document.getElementById('logoutBtn').style.display = 'flex';
        document.getElementById('userName').textContent = currentUser.name;
        document.getElementById('userInfoBar').style.display = 'inline-flex';
        document.getElementById('userInfoName').textContent = 'Chào mừng, ' + currentUser.name;
        // Admin elements
        document.querySelectorAll('.admin-only').forEach(el => {
            el.classList.toggle('visible', isAdmin);
        });
        document.getElementById('adminNotiInput').style.display = isAdmin ? 'flex' : 'none';
    }

    function logout() {
        currentUser = null;
        isAdmin = false;
        localStorage.removeItem('teacheredu_user');
        document.getElementById('loginNavBtn').style.display = 'block';
        document.getElementById('userGreeting').style.display = 'none';
        document.getElementById('userIcon').style.display = 'none';
        document.getElementById('changePassBtn').style.display = 'none';
        document.getElementById('logoutBtn').style.display = 'none';
        document.getElementById('userInfoBar').style.display = 'none';
        document.querySelectorAll('.admin-only').forEach(el => el.classList.remove('visible'));
        document.getElementById('adminNotiInput').style.display = 'none';
        showToast('Đã đăng xuất thành công', 'success');
        showAuthModal();
    }

    // ============================
    // AUTH MODAL
    // ============================
    function initAuth() {
        document.getElementById('btnRegister').addEventListener('click', handleRegister);
        document.getElementById('btnLogin').addEventListener('click', handleLogin);
        document.getElementById('btnForgot').addEventListener('click', handleForgot);
        document.getElementById('btnReset').addEventListener('click', handleReset);
        document.getElementById('btnCancelUpload').addEventListener('click', () => { document.getElementById('uploadModal').classList.remove('active'); });
    }

    function showAuthModal() { document.getElementById('authModal').classList.add('active'); switchAuth('register'); }
    function hideAuthModal() { document.getElementById('authModal').classList.remove('active'); }

    function switchAuth(type) {
        document.getElementById('registerForm').style.display = 'none';
        document.getElementById('loginForm').style.display = 'none';
        document.getElementById('forgotForm').style.display = 'none';
        document.getElementById('resetForm').style.display = 'none';
        document.getElementById(type + 'Form').style.display = 'block';
    }

    function selectGender(gender) {
        selectedGender = gender;
        document.querySelectorAll('.gender-option').forEach(opt => {
            opt.classList.toggle('selected', opt.dataset.gender === gender);
        });
    }

    function handleRegister() {
        const name = document.getElementById('regName').value.trim();
        const email = document.getElementById('regEmail').value.trim();
        const phone = document.getElementById('regPhone').value.trim();
        const password = document.getElementById('regPassword').value;

        if (!name || !email || !phone || !password) { showToast('Vui lòng điền đầy đủ thông tin', 'error'); return; }
        if (!phone.startsWith('0') || phone.length !== 10 || !/^\d+$/.test(phone)) { showToast('Số điện thoại phải bắt đầu bằng 0 và đủ 10 số', 'error'); return; }
        if (!email.includes('@')) { showToast('Email không hợp lệ', 'error'); return; }

        // Check if email already exists
        const users = JSON.parse(localStorage.getItem('teacheredu_users') || '[]');
        if (users.find(u => u.email === email)) { showToast('Email đã được đăng ký', 'error'); return; }

        const newUser = { name, email, phone, password, gender: selectedGender, faceData: faceData, createdAt: new Date().toISOString() };
        users.push(newUser);
        localStorage.setItem('teacheredu_users', JSON.stringify(users));
        localStorage.setItem('teacheredu_user', JSON.stringify(newUser));

        currentUser = newUser;
        isAdmin = (email === ADMIN_EMAIL || email === ADMIN_EMAIL2);
        updateUIForUser();
        hideAuthModal();
        showToast('Đăng ký thành công! Chào mừng ' + name, 'success');
        faceData = null;
        document.getElementById('regFaceId').classList.remove('face-captured');
    }

    function handleLogin() {
        const email = document.getElementById('loginEmail').value.trim();
        const password = document.getElementById('loginPassword').value;

        if (!email || !password) { showToast('Vui lòng nhập email và mật khẩu', 'error'); return; }

        // Check admin
        if (email === ADMIN_EMAIL && password === ADMIN_PASSWORD) {
            const adminUser = { name: 'Admin', email: ADMIN_EMAIL, phone: '0969283163', gender: 'male' };
            localStorage.setItem('teacheredu_user', JSON.stringify(adminUser));
            currentUser = adminUser;
            isAdmin = true;
            updateUIForUser();
            hideAuthModal();
            showToast('Đăng nhập thành công! Xin chào Admin', 'success');
            return;
        }

        const users = JSON.parse(localStorage.getItem('teacheredu_users') || '[]');
        const user = users.find(u => u.email === email && u.password === password);

        if (!user) { showToast('Email hoặc mật khẩu không đúng', 'error'); return; }

        localStorage.setItem('teacheredu_user', JSON.stringify(user));
        currentUser = user;
        isAdmin = (email === ADMIN_EMAIL || email === ADMIN_EMAIL2);
        updateUIForUser();
        hideAuthModal();
        showToast('Đăng nhập thành công! Chào mừng ' + user.name, 'success');
    }

    function showForgotPassword() {
        switchAuth('forgot');
    }

    function handleForgot() {
        const email = document.getElementById('forgotEmail').value.trim();
        if (!email) { showToast('Vui lòng nhập email', 'error'); return; }

        const users = JSON.parse(localStorage.getItem('teacheredu_users') || '[]');
        if (!users.find(u => u.email === email)) { showToast('Email chưa được đăng ký', 'error'); return; }

        const timerEl = document.getElementById('countdownTimer');
        timerEl.style.display = 'block';
        document.getElementById('btnForgot').disabled = true;
        let seconds = 300; // 5 minutes

        countdownInterval = setInterval(() => {
            seconds--;
            const m = Math.floor(seconds / 60).toString().padStart(2, '0');
            const s = (seconds % 60).toString().padStart(2, '0');
            timerEl.textContent = `Vui lòng chờ: ${m}:${s}`;
            if (seconds <= 0) {
                clearInterval(countdownInterval);
                timerEl.style.display = 'none';
                document.getElementById('btnForgot').disabled = false;
                switchAuth('reset');
            }
        }, 1000);
    }

    function handleReset() {
        const newPass = document.getElementById('newPassword').value;
        if (!newPass) { showToast('Vui lòng nhập mật khẩu mới', 'error'); return; }
        if (!faceData) { showToast('Vui lòng quét Face ID để xác thực', 'error'); return; }

        const email = document.getElementById('forgotEmail').value.trim();
        let users = JSON.parse(localStorage.getItem('teacheredu_users') || '[]');
        const idx = users.findIndex(u => u.email === email);
        if (idx !== -1) {
            users[idx].password = newPass;
            users[idx].faceData = faceData;
            localStorage.setItem('teacheredu_users', JSON.stringify(users));
            showToast('Đổi mật khẩu thành công! Vui lòng đăng nhập lại', 'success');
            switchAuth('login');
            faceData = null;
        }
    }

    // ============================
    // FACE ID MODAL
    // ============================
    function initFaceModal() {
        document.getElementById('btnCaptureFace').addEventListener('click', captureFace);
    }

    function openFaceModal(action) {
        faceAction = action;
        document.getElementById('faceModal').classList.add('active');
        startCamera();
    }

    function closeFaceModal() {
        document.getElementById('faceModal').classList.remove('active');
        stopCamera();
    }

    function startCamera() {
        const video = document.getElementById('faceVideo');
        navigator.mediaDevices.getUserMedia({ video: { facingMode: 'user' } })
            .then(stream => { video.srcObject = stream; })
            .catch(err => { showToast('Không thể truy cập camera. Vui lòng cho phép quyền camera.', 'error'); });
    }

    function stopCamera() {
        const video = document.getElementById('faceVideo');
        if (video.srcObject) {
            video.srcObject.getTracks().forEach(t => t.stop());
            video.srcObject = null;
        }
    }

    function captureFace() {
        const video = document.getElementById('faceVideo');
        const canvas = document.createElement('canvas');
        canvas.width = video.videoWidth || 400;
        canvas.height = video.videoHeight || 300;
        const ctx = canvas.getContext('2d');
        ctx.drawImage(video, 0, 0, canvas.width, canvas.height);
        faceData = canvas.toDataURL('image/png');
        closeFaceModal();

        if (faceAction === 'register') {
            document.getElementById('regFaceId').classList.add('face-captured');
            document.querySelector('#regFaceId i').className = 'fas fa-check-circle';
            document.querySelector('#regFaceId p').textContent = 'Face ID đã được lưu';
        } else if (faceAction === 'change') {
            document.getElementById('changeFaceId').classList.add('face-captured');
            document.querySelector('#changeFaceId i').className = 'fas fa-check-circle';
            document.querySelector('#changeFaceId p').textContent = 'Face ID đã được cập nhật';
        }
        showToast('Face ID đã được lưu thành công', 'success');
    }

    // ============================
    // PASSWORD CHANGE
    // ============================
    function initPasswordChange() {
        document.getElementById('btnChangePassword').addEventListener('click', () => {
            const current = document.getElementById('currentPassword').value;
            const newPass = document.getElementById('newPassChange').value;
            if (!current || !newPass) { showToast('Vui lòng nhập đầy đủ thông tin', 'error'); return; }
            let users = JSON.parse(localStorage.getItem('teacheredu_users') || '[]');
            const idx = users.findIndex(u => u.email === currentUser.email && u.password === current);
            if (idx === -1) { showToast('Mật khẩu hiện tại không đúng', 'error'); return; }
            users[idx].password = newPass;
            if (faceData) users[idx].faceData = faceData;
            localStorage.setItem('teacheredu_users', JSON.stringify(users));
            currentUser.password = newPass;
            localStorage.setItem('teacheredu_user', JSON.stringify(currentUser));
            document.getElementById('passwordModal').classList.remove('active');
            showToast('Cập nhật thành công!', 'success');
            faceData = null;
        });
        document.getElementById('btnCancelChange').addEventListener('click', () => {
            document.getElementById('passwordModal').classList.remove('active');
        });
    }

    // ============================
    // LEARNING MATERIALS
    // ============================
    function initMaterials() {
        renderMaterials();
        document.querySelectorAll('.category-list li').forEach(item => {
            item.addEventListener('click', () => {
                document.querySelectorAll('.category-list li').forEach(i => i.classList.remove('active'));
                item.classList.add('active');
                currentCategory = item.dataset.category;
                renderMaterials();
            });
        });
        document.getElementById('materialSearch').addEventListener('input', renderMaterials);
    }

    function renderMaterials() {
        const search = document.getElementById('materialSearch').value.toLowerCase();
        const filtered = defaultMaterials.filter(m => {
            const matchCat = currentCategory === 'all' || m.category === currentCategory;
            const matchSearch = m.title.toLowerCase().includes(search) || m.desc.toLowerCase().includes(search);
            return matchCat && matchSearch;
        });
        const grid = document.getElementById('productsGrid');
        grid.innerHTML = filtered.map(m => `
            <div class="product-card">
                <div style="position:relative;">
                    <img class="product-img" src="${m.image}" alt="${m.title}" onerror="this.src='https://via.placeholder.com/400x200?text=${encodeURIComponent(m.title)}'">
                    <span class="product-badge">${getCategoryName(m.category)}</span>
                </div>
                <div class="product-body">
                    <h3>${m.title}</h3>
                    <p>${m.desc}</p>
                    <div class="product-meta">
                        <span style="color: var(--text-gray); font-size: 13px;"><i class="fas fa-eye" style="margin-right:4px;"></i> ${Math.floor(Math.random() * 5000 + 1000)}</span>
                        <a href="${m.link}" target="_blank" class="btn-view">Xem Bài</a>
                    </div>
                </div>
            </div>
        `).join('');
    }

    function getCategoryName(cat) {
        const map = { matter: 'Vật lý', plants: 'Sinh học', fungi: 'Nấm', bacteria: 'Vi khuẩn', health: 'Sức khỏe', environment: 'Môi trường', earth: 'Địa lý', community: 'Cộng đồng' };
        return map[cat] || 'Khoa học';
    }

    // ============================
    // POWERPOINT UPLOAD
    // ============================
    function initUpload() {
        document.getElementById('btnUploadPPT').addEventListener('click', () => { document.getElementById('uploadModal').classList.add('active'); });
        document.getElementById('uploadImageArea').addEventListener('click', () => { document.getElementById('productImage').click(); });
        document.getElementById('productImage').addEventListener('change', handleProductImage);
        document.getElementById('btnSubmitUpload').addEventListener('click', submitProduct);
        document.getElementById('pptSearch').addEventListener('input', renderPPT);
        document.getElementById('btnLoadMore').addEventListener('click', () => { displayedPptCount += 10; renderPPT(); });
        renderPPT();
    }

    let productImageData = null;

    function handleProductImage(e) {
        const file = e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (ev) => {
            productImageData = ev.target.result;
            document.getElementById('uploadImageArea').innerHTML = `<img src="${productImageData}" style="max-width:100%; max-height:100%; border-radius:12px;">`;
        };
        reader.readAsDataURL(file);
    }

    function submitProduct() {
        const name = document.getElementById('productName').value.trim();
        const desc = document.getElementById('productDesc').value.trim();
        const link = document.getElementById('productLink').value.trim();
        if (!name || !desc || !link || !productImageData) { showToast('Vui lòng điền đầy đủ thông tin', 'error'); return; }

        document.getElementById('uploadActions').style.display = 'none';
        document.getElementById('uploadProgress').classList.add('active');
        const fill = document.getElementById('progressBarFill');
        let progress = 0;
        const interval = setInterval(() => {
            progress += 1;
            fill.style.width = progress + '%';
            if (progress >= 100) {
                clearInterval(interval);
                const product = { id: Date.now(), name, desc, link, image: productImageData, createdAt: new Date().toISOString() };
                pptProducts.unshift(product);
                localStorage.setItem('teacheredu_ppt', JSON.stringify(pptProducts));
                showToast('Đăng sản phẩm thành công! Tất cả người dùng đã có thể xem.', 'success');
                document.getElementById('uploadModal').classList.remove('active');
                document.getElementById('uploadActions').style.display = 'flex';
                document.getElementById('uploadProgress').classList.remove('active');
                fill.style.width = '0%';
                productImageData = null;
                document.getElementById('uploadImageArea').innerHTML = '<i class="fas fa-image" style="font-size: 48px; color: #CBD5E1; margin-bottom: 12px;"></i><p style="color: var(--text-gray);">Nhấn để chọn ảnh</p><input type="file" id="productImage" accept="image/*" style="display:none;">';
                document.getElementById('productName').value = '';
                document.getElementById('productDesc').value = '';
                document.getElementById('productLink').value = '';
                renderPPT();
            }
        }, 1200); // 2 minutes total (1200ms * 100 = 120000ms)
    }

    function renderPPT() {
        const search = document.getElementById('pptSearch').value.toLowerCase();
        const filtered = pptProducts.filter(p => p.name.toLowerCase().includes(search) || p.desc.toLowerCase().includes(search));
        const toShow = filtered.slice(0, displayedPptCount);
        const grid = document.getElementById('pptGrid');
        if (toShow.length === 0) {
            grid.innerHTML = '<div style="text-align:center; padding: 60px; color: var(--text-gray); grid-column: 1/-1;"><i class="fas fa-folder-open" style="font-size: 48px; margin-bottom: 16px; display:block;"></i>Chưa có sản phẩm nào. Admin có thể đăng sản phẩm mới.</div>';
        } else {
            grid.innerHTML = toShow.map(p => `
                <div class="product-card">
                    <div style="position:relative;">
                        <img class="product-img" src="${p.image}" alt="${p.name}" style="height:220px;">
                    </div>
                    <div class="product-body">
                        <h3>${p.name}</h3>
                        <p>${p.desc}</p>
                        <div class="product-meta">
                            <span style="color: var(--text-gray); font-size: 13px;">${new Date(p.createdAt).toLocaleDateString('vi-VN')}</span>
                            <div>
                                ${isAdmin ? `<button class="btn-view" style="background: var(--red); margin-right:8px;" onclick="deletePPT(${p.id})"><i class="fas fa-trash"></i></button>` : ''}
                                <a href="${p.link}" target="_blank" class="btn-view">Tải ngay</a>
                            </div>
                        </div>
                    </div>
                </div>
            `).join('');
        }
        document.getElementById('btnLoadMore').style.display = (filtered.length > displayedPptCount) ? 'block' : 'none';
    }

    function deletePPT(id) {
        if (!confirm('Bạn có chắc muốn xóa sản phẩm này?')) return;
        pptProducts = pptProducts.filter(p => p.id !== id);
        localStorage.setItem('teacheredu_ppt', JSON.stringify(pptProducts));
        renderPPT();
        showToast('Đã xóa sản phẩm', 'success');
    }

    // ============================
    // CLASSROOM MANAGEMENT
    // ============================
    function initClassroom() {
        // Render class grid
        const classGrid = document.getElementById('classGrid');
        classGrid.innerHTML = classes.map(c => `<div class="class-item" data-class="${c}" onclick="selectClass('${c}')">${c}</div>`).join('');

        // Render grade grid
        const gradeGrid = document.getElementById('gradeGrid');
        gradeGrid.innerHTML = grades.map(g => `<div class="class-item" onclick="showToast('Đã chọn ${g}', 'success')">${g}</div>`).join('');

        // Tab switching
        document.querySelectorAll('.classroom-tab').forEach(tab => {
            tab.addEventListener('click', () => {
                document.querySelectorAll('.classroom-tab').forEach(t => t.classList.remove('active'));
                document.querySelectorAll('.classroom-panel').forEach(p => p.classList.remove('active'));
                tab.classList.add('active');
                document.getElementById('panel-' + tab.dataset.tab).classList.add('active');
            });
        });

        // Health file upload
        document.getElementById('healthFileUpload').addEventListener('click', () => document.getElementById('healthFileInput').click());
        document.getElementById('healthFileInput').addEventListener('change', handleHealthFile);

        renderScoreTable();
    }

    function selectClass(className) {
        currentClass = className;
        document.querySelectorAll('#classGrid .class-item').forEach(item => {
            item.classList.toggle('active', item.dataset.class === className);
        });
        const classStudents = students.filter(s => s.class === className);
        const container = document.getElementById('classStudents');
        if (classStudents.length === 0) {
            container.innerHTML = '<p style="color: var(--text-gray); padding: 20px;">Chưa có dữ liệu học sinh cho lớp này.</p>';
            return;
        }
        container.innerHTML = `
            <h3 style="margin-bottom: 16px;">Danh sách lớp ${className}</h3>
            <div class="classroom-grid" style="grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));">
                ${classStudents.map((s, i) => `
                    <div style="padding: 16px; border: 1px solid #E2E8F0; border-radius: 12px; text-align: center;">
                        <div style="width: 50px; height: 50px; background: linear-gradient(135deg, #3B82F6, #1D4ED8); border-radius: 50%; margin: 0 auto 10px; display: flex; align-items: center; justify-content: center; color: white; font-weight: 700;">${i+1}</div>
                        <div style="font-weight: 600;">${s.name}</div>
                        <div style="font-size: 12px; color: var(--text-gray); margin-top: 4px;">TB: ${((s.scores.oral + s.scores.test15 + s.scores.test1) / 3).toFixed(1)}</div>
                    </div>
                `).join('')}
            </div>
        `;
    }

    function renderScoreTable() {
        const container = document.getElementById('scoreTableContainer');
        container.innerHTML = `
            <table class="student-table">
                <thead>
                    <tr><th>Họ tên</th><th>Lớp</th><th>Miệng</th><th>15 phút</th><th>1 tiết</th><th>Trung bình</th><th>Thao tác</th></tr>
                </thead>
                <tbody>
                    ${students.map(s => `
                        <tr>
                            <td><strong>${s.name}</strong></td>
                            <td>${s.class}</td>
                            <td><input class="score-input" type="number" value="${s.scores.oral}" min="0" max="10" step="0.5"></td>
                            <td><input class="score-input" type="number" value="${s.scores.test15}" min="0" max="10" step="0.5"></td>
                            <td><input class="score-input" type="number" value="${s.scores.test1}" min="0" max="10" step="0.5"></td>
                            <td><strong>${((s.scores.oral + s.scores.test15 + s.scores.test1) / 3).toFixed(1)}</strong></td>
                            <td>
                                <button class="btn-sm btn-add" onclick="adjustScore(this, 0.5)"><i class="fas fa-plus"></i></button>
                                <button class="btn-sm btn-sub" onclick="adjustScore(this, -0.5)"><i class="fas fa-minus"></i></button>
                            </td>
                        </tr>
                    `).join('')}
                </tbody>
            </table>
        `;
    }

    function adjustScore(btn, amount) {
        const row = btn.closest('tr');
        const avgCell = row.querySelector('td:nth-child(6) strong');
        let current = parseFloat(avgCell.textContent) || 0;
        current = Math.max(0, Math.min(10, current + amount));
        avgCell.textContent = current.toFixed(1);
        showToast(amount > 0 ? 'Đã cộng điểm' : 'Đã trừ điểm', 'success');
    }

    function handleHealthFile(e) {
        const file = e.target.files[0];
        if (!file) return;
        showToast('Đã tải file: ' + file.name, 'success');
        // Simulate reading file and creating health table
        const container = document.getElementById('healthTableContainer');
        container.innerHTML = `
            <table class="student-table">
                <thead><tr><th>Họ tên</th><th>Lớp</th><th>Tình trạng sức khỏe</th><th>Ghi chú</th></tr></thead>
                <tbody>
                    ${students.map(s => `
                        <tr>
                            <td><strong>${s.name}</strong></td>
                            <td>${s.class}</td>
                            <td><span class="health-status ${s.health === 'good' ? 'health-good' : s.health === 'warning' ? 'health-warning' : 'health-bad'}">${s.health === 'good' ? 'Tốt' : s.health === 'warning' ? 'Cần theo dõi' : 'Cần chăm sóc'}</span></td>
                            <td><input type="text" placeholder="Nhập ghi chú..." style="border:1px solid #E2E8F0; padding:6px 10px; border-radius:6px; width:100%;"></td>
                        </tr>
                    `).join('')}
                </tbody>
            </table>
        `;
    }

    // ============================
    // NOTIFICATION SYSTEM
    // ============================
    function initNotification() {
        document.getElementById('notificationBell').addEventListener('click', () => {
            document.getElementById('notificationPanel').classList.toggle('active');
            renderNotifications();
        });
        // Add default welcome notification
        if (notifications.length === 0) {
            notifications.push({ id: 1, title: 'Chào mừng đến TeacherEdu!', body: 'Cảm ơn bạn đã sử dụng nền tảng học liệu số của chúng tôi.', time: new Date().toISOString(), read: false });
            localStorage.setItem('teacheredu_noti', JSON.stringify(notifications));
        }
    }

    function renderNotifications() {
        const list = document.getElementById('notificationList');
        if (notifications.length === 0) {
            list.innerHTML = '<div style="padding: 40px; text-align: center; color: var(--text-gray);"><i class="fas fa-inbox" style="font-size: 32px; margin-bottom: 12px; display: block;"></i>Không có thông báo</div>';
            return;
        }
        list.innerHTML = notifications.map(n => `
            <div class="notification-item ${n.read ? '' : 'unread'}" onclick="readNoti(${n.id})">
                <div class="noti-title">${n.title}</div>
                <div class="noti-body">${n.body}</div>
                <div class="noti-time">${new Date(n.time).toLocaleString('vi-VN')}</div>
            </div>
        `).join('');
    }

    function readNoti(id) {
        const n = notifications.find(x => x.id === id);
        if (n) { n.read = true; localStorage.setItem('teacheredu_noti', JSON.stringify(notifications)); updateNotiBadge(); renderNotifications(); }
    }

    function markAllRead() {
        notifications.forEach(n => n.read = true);
        localStorage.setItem('teacheredu_noti', JSON.stringify(notifications));
        updateNotiBadge();
        renderNotifications();
    }

    function updateNotiBadge() {
        const unread = notifications.filter(n => !n.read).length;
        const badge = document.getElementById('notiBadge');
        if (unread > 0) { badge.style.display = 'flex'; badge.textContent = unread; }
        else { badge.style.display = 'none'; }
    }

    function sendAdminNotification() {
        const text = document.getElementById('adminNotiText').value.trim();
        if (!text) return;
        const newNoti = { id: Date.now(), title: 'Thông báo từ Admin', body: text, time: new Date().toISOString(), read: false };
        notifications.unshift(newNoti);
        localStorage.setItem('teacheredu_noti', JSON.stringify(notifications));
        document.getElementById('adminNotiText').value = '';
        updateNotiBadge();
        renderNotifications();
        showToast('Thông báo đã gửi đến tất cả người dùng', 'success');
    }

    // ============================
    // TOAST SYSTEM
    // ============================
    function showToast(message, type = 'info') {
        const container = document.getElementById('toastContainer');
        const toast = document.createElement('div');
        toast.className = 'toast ' + type;
        const icon = type === 'success' ? 'fa-check-circle' : type === 'error' ? 'fa-exclamation-circle' : 'fa-info-circle';
        const color = type === 'success' ? 'var(--green)' : type === 'error' ? 'var(--red)' : 'var(--primary-blue)';
        toast.innerHTML = `<i class="fas ${icon}" style="color:${color};"></i><span>${message}</span>`;
        container.appendChild(toast);
        setTimeout(() => { toast.remove(); }, 4000);
    }

    // ============================
    // ANTI-SCREENSHOT
    // ============================
    function initAntiScreenshot() {
        // Detect print attempts
        window.addEventListener('beforeprint', () => { document.getElementById('antiScreenshot').style.opacity = '1'; });
        window.addEventListener('afterprint', () => { document.getElementById('antiScreenshot').style.opacity = '0'; });
        // Disable right-click on images
        document.addEventListener('contextmenu', e => {
            if (e.target.tagName === 'IMG') { e.preventDefault(); showToast('Không thể sao chép hình ảnh từ trang web này', 'error'); }
        });
        // Disable drag on images
        document.addEventListener('dragstart', e => { if (e.target.tagName === 'IMG') { e.preventDefault(); } });
        // Detect screenshot keys (basic)
        document.addEventListener('keydown', e => {
            if ((e.key === 'PrintScreen') || (e.ctrlKey && e.key === 'p') || (e.metaKey && e.shiftKey && e.key === '3') || (e.metaKey && e.shiftKey && e.key === '4')) {
                document.getElementById('antiScreenshot').style.opacity = '1';
                setTimeout(() => { document.getElementById('antiScreenshot').style.opacity = '0'; }, 2000);
            }
        });
    }

    // ============================
    // SUPPORT PAGES
    // ============================
    function showSupport(type) {
        const content = {
            guide: 'Hướng dẫn sử dụng TeacherEdu:\n\n1. Đăng ký/Đăng nhập tài khoản\n2. Khám phá kho học liệu số phong phú\n3. Sử dụng trò chơi tương tác để giảng dạy\n4. Quản lý lớp học và điểm số\n5. Tải PowerPoint cho bài giảng',
            faq: 'Câu hỏi thường gặp:\n\nQ: Làm sao đăng ký tài khoản?\nA: Nhấn Đăng ký và điền đầy đủ thông tin.\n\nQ: Quên mật khẩu phải làm sao?\nA: Nhấn Quên mật khẩu và làm theo hướng dẫn.\n\nQ: Có miễn phí không?\nA: Cơ bản là miễn phí, có thêm gói nâng cao.',
            terms: 'Điều khoản sử dụng:\n\n1. Không chia sẻ tài khoản cho người khác\n2. Không sao chép nội dung trái phép\n3. Sử dụng cho mục đích giáo dục\n4. Tuân thủ pháp luật Việt Nam\n5. Chịu trách nhiệm với thông tin cá nhân',
            privacy: 'Chính sách bảo mật:\n\n1. Chúng tôi bảo vệ thông tin cá nhân của bạn\n2. Face ID được mã hóa và lưu trữ an toàn\n3. Không chia sẻ dữ liệu với bên thứ ba\n4. Bạn có quyền xóa dữ liệu bất cứ lúc nào\n5. Sử dụng công nghệ bảo mật tiên tiến',
            contact: 'Liên hệ hỗ trợ:\n\nHotline: 0969 283 163\nEmail: dinhgiassd@gmail.com\nWebsite: TeacherEdu.vn\n\nChúng tôi hỗ trợ 24/7.'
        };
        alert(content[type] || 'Thông tin hỗ trợ');
    }

    // Close modals on backdrop click
    document.getElementById('authModal').addEventListener('click', e => { if (e.target === e.currentTarget) hideAuthModal(); });
    document.getElementById('uploadModal').addEventListener('click', e => { if (e.target === e.currentTarget) document.getElementById('uploadModal').classList.remove('active'); });
    document.getElementById('passwordModal').addEventListener('click', e => { if (e.target === e.currentTarget) document.getElementById('passwordModal').classList.remove('active'); });
    </script>
</body>
</html>
