<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>企業快捷通訊系統</title>
    <style>
        :root {
            --primary: #0067b8;
            --bg-gray: #f4f7f9;
            --text-dark: #333;
            --shadow: 0 4px 12px rgba(0,0,0,0.15);
        }

        body {
            font-family: "Microsoft JhengHei", sans-serif;
            background-color: #cfd8dc;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
        }

        .phone-mockup {
            width: 375px;
            height: 780px;
            background: white;
            border-radius: 35px;
            border: 10px solid #222;
            position: relative;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            box-shadow: 0 25px 50px rgba(0,0,0,0.3);
        }

        .app-header {
            background: var(--primary);
            color: white;
            padding: 18px;
            text-align: center;
            font-weight: bold;
            font-size: 18px;
        }

        .content {
            flex: 1;
            background: var(--bg-gray);
            padding: 12px;
            overflow-y: auto;
        }

        /* 搜尋框區域 */
        .search-area {
            background: white;
            padding: 15px;
            border-radius: 12px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
            margin-bottom: 15px;
            position: sticky;
            top: 0;
            z-index: 5;
        }

        .search-area input {
            width: 100%;
            border: 1px solid #ddd;
            padding: 12px;
            border-radius: 10px;
            box-sizing: border-box;
            outline: none;
            font-size: 14px;
            color: #333;
        }

        /* 階層資料夾 */
        .dept-folder {
            margin-bottom: 8px;
            border-radius: 10px;
            background: white;
            overflow: hidden;
            border: 1px solid #eee;
        }

        .dept-title {
            padding: 12px 15px;
            background: #fff;
            display: flex;
            justify-content: space-between;
            align-items: center;
            cursor: pointer;
            font-weight: bold;
            color: var(--primary);
            font-size: 15px;
        }

        .dept-title::after {
            content: '▼';
            font-size: 10px;
            color: #bbb;
            transition: transform 0.3s;
        }

        /* 初始狀態預設關閉子層 */
        .dept-folder.closed > .dept-children { display: none; }
        .dept-folder.closed > .dept-title::after { transform: rotate(-90deg); }

        .dept-children { padding-left: 10px; background: #fdfdfd; }

        /* 同仁資訊卡片 */
        .person-card {
            padding: 15px;
            border-top: 1px solid #f0f0f0;
            cursor: pointer;
        }

        .person-card:active { background: #eef6ff; }

        .person-row { display: flex; justify-content: space-between; align-items: baseline; }
        .person-name { font-weight: 800; color: #222; font-size: 16px; }
        .person-ext { color: var(--primary); font-weight: 900; font-size: 15px; }
        .person-full-dept { font-size: 12px; color: #777; margin-top: 4px; line-height: 1.4; }

        /* 底部發送彈窗 */
        .overlay {
            position: absolute;
            top: 0; left: 0; right: 0; bottom: 0;
            background: rgba(0,0,0,0.6);
            display: none;
            z-index: 100;
        }

        .bottom-popup {
            position: absolute;
            bottom: 0; left: 0; right: 0;
            background: white;
            border-radius: 20px 20px 0 0;
            padding: 20px;
            z-index: 101;
            transform: translateY(100%);
            transition: transform 0.3s ease;
        }

        .bottom-popup.active { transform: translateY(0); }

        .msg-input-area {
            background: #f1f3f5;
            padding: 12px;
            border-radius: 12px;
            margin: 15px 0;
            border: 1px solid #e0e0e0;
        }

        .msg-input-area textarea {
            width: 100%;
            height: 70px;
            border: none;
            background: transparent;
            font-size: 15px;
            outline: none;
            resize: none;
            font-family: inherit;
        }

        .btn-confirm {
            width: 100%;
            background: var(--primary);
            color: white;
            border: none;
            padding: 16px;
            border-radius: 12px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
        }

        /* 接收端預覽 */
        .receive-preview {
            background: white;
            border-radius: 15px;
            padding: 20px;
            box-shadow: var(--shadow);
            text-align: center;
        }

        .call-action {
            display: block;
            background: #28a745;
            color: white;
            text-decoration: none;
            padding: 16px;
            border-radius: 50px;
            margin-top: 25px;
            font-weight: bold;
            font-size: 18px;
        }
    </style>
</head>
<body>

<div class="phone-mockup">
    <div class="app-header">通訊錄快捷聯繫</div>
    
    <div class="content" id="viewContainer">
        <div class="search-area">
            <input type="text" id="keywordSearch" placeholder="搜尋同仁姓名輸入「部門或姓名」" onkeyup="filterList()">
        </div>

        <div id="contactList">
            <div class="dept-folder closed" id="rootDept">
                <div class="dept-title" onclick="toggleDept(this)">管理本部</div>
                <div class="dept-children">
                    <div class="person-card" onclick="openPopup('黃丁助', '管理本部', '6000')">
                        <div class="person-row">
                            <span class="person-name">黃丁助</span>
                            <span class="person-ext">📞 6000</span>
                        </div>
                        <div class="person-full-dept">管理本部</div>
                    </div>

                    <div class="dept-folder closed">
                        <div class="dept-title" onclick="toggleDept(this)">總務管理部</div>
                        <div class="dept-children">
                            <div class="person-card" onclick="openPopup('洪文財', '管理本部 總務管理部', '6026')">
                                <div class="person-row">
                                    <span class="person-name">洪文財</span>
                                    <span class="person-ext">📞 6026</span>
                                </div>
                                <div class="person-full-dept">管理本部 / 總務管理部</div>
                            </div>
                            <div class="person-card" onclick="openPopup('陳顗倫', '管理本部 總務管理部', '6022')">
                                <div class="person-row">
                                    <span class="person-name">陳顗倫</span>
                                    <span class="person-ext">📞 6022</span>
                                </div>
                                <div class="person-full-dept">管理本部 / 總務管理部</div>
                            </div>

                            <div class="dept-folder closed">
                                <div class="dept-title" onclick="toggleDept(this)">福利服務組</div>
                                <div class="dept-children">
                                    <div class="person-card" onclick="openPopup('吳立德', '福利服務組', '6014')">
                                        <div class="person-row">
                                            <span class="person-name">吳立德</span>
                                            <span class="person-ext">📞 6014</span>
                                        </div>
                                        <div class="person-full-dept">管理本部 / 總務管理部 / 福利服務組</div>
                                    </div>
                                    <div class="person-card" onclick="openPopup('方嘉玲', '福利服務組', '6024')">
                                        <div class="person-row">
                                            <span class="person-name">方嘉玲</span>
                                            <span class="person-ext">📞 6024</span>
                                        </div>
                                        <div class="person-full-dept">管理本部 / 總務管理部 / 福利服務組</div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div class="overlay" id="overlay" onclick="closePopup()"></div>
    <div class="bottom-popup" id="popup">
        <div style="width: 40px; height: 4px; background: #ddd; margin: 0 auto 15px; border-radius: 2px;"></div>
        <div id="targetDisplay" style="font-weight: bold; color: #333;"></div>
        
        <div class="msg-input-area">
            <textarea id="msgContent">我是 ooo 公務洽談請回電分機 zzzz</textarea>
            <div style="text-align: right; color: #aaa; font-size: 11px;">(限制 20 字)</div>
        </div>
        <button class="btn-confirm" onclick="confirmSend()">確認發送</button>
    </div>

    <div style="height: 60px; background: white; border-top: 1px solid #eee; display: flex; justify-content: space-around; align-items: center; font-size: 20px;">
        <span>🏠</span><span style="color: var(--primary);">🔍</span><span>💬</span>
    </div>
</div>

<script>
    function toggleDept(el) {
        el.parentElement.classList.toggle('closed');
        event.stopPropagation();
    }

    function filterList() {
        let input = document.getElementById('keywordSearch').value.toLowerCase();
        let cards = document.getElementsByClassName('person-card');
        let folders = document.getElementsByClassName('dept-folder');
        
        for (let folder of folders) { 
            if (input.length > 0) {
                folder.classList.remove('closed'); // 搜尋時自動展開所有部門
            } else if (folder.id !== "rootDept") {
                // 搜尋清空時，除了根部門外其餘縮回（可視需求調整）
                // folder.classList.add('closed'); 
            }
        }
        
        for (let card of cards) {
            card.style.display = card.innerText.toLowerCase().includes(input) ? "block" : "none";
        }
    }

    function openPopup(name, dept, ext) {
        document.getElementById('targetDisplay').innerHTML = `發送至：<span style="color:var(--primary); font-size:18px;">${name}</span><br><small style="color:#666;">${dept} (分機: ${ext})</small>`;
        document.getElementById('overlay').style.display = 'block';
        setTimeout(() => document.getElementById('popup').classList.add('active'), 10);
    }

    function closePopup() {
        document.getElementById('popup').classList.remove('active');
        setTimeout(() => document.getElementById('overlay').style.display = 'none', 300);
    }

    function confirmSend() {
        const msg = document.getElementById('msgContent').value;
        alert('發送成功！');
        closePopup();
        document.getElementById('viewContainer').innerHTML = `
            <div class="receive-preview">
                <div style="color:#0067b8; font-weight:bold; margin-bottom:15px;">對方收到訊息預覽</div>
                <div style="background:#f0f4f8; padding:18px; border-radius:12px; text-align:left; border:1px solid #d1d9e6;">${msg}</div>
                <a href="tel:063560511" class="call-action">📞 一鍵直撥 063560511</a>
                <p style="font-size:12px; color:#999; margin-top:20px;">點擊綠色按鈕即可立即聯繫</p>
            </div>
            <button onclick="location.reload()" style="width:100%; margin-top:30px; background:none; border:none; color:var(--primary); cursor:pointer;">← 返回搜尋</button>
        `;
    }
</script>

</body>
</html>
