background: #7dd3fc;
            transform: scale(1.02);
        }

        /* ĐỔI MÀU CHO NGƯỜI THỨ 2 */
        .card-linh { border-bottom: 5px solid #fbbf24; }
        .card-linh .avatar { border-color: #fbbf24; }
        .card-linh .section-title { color: #fbbf24; }
        .card-linh .tag { background: rgba(251, 191, 36, 0.1); border-color: rgba(251, 191, 36, 0.2); }
        .card-linh .btn-mail { background: #fbbf24; }

        /* MOBILE */
        @media (max-width: 480px) {
            .container { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>

    <div class="container">
        
        <div class="profile-card">
            <img src="https://ui-avatars.com/api/?name=Minh+Dat&background=38bdf8&color=fff" alt="Huỳnh Minh Đạt" class="avatar">
            <h2>Huỳnh Minh Đạt</h2>
            <span class="phone">📞 0123456789</span>
            
            <p class="section-title">Sở thích & Công việc</p>
            <div class="tags">
                <span class="tag">⚽ Bóng đá</span>
                <span class="tag">🎨 vẽ</span>
                <span class="tag">💻 Thiết Kế</span>
            </div>
            
            <a href="mailto:huynhminhdat@gmail.com" class="btn-mail">Gửi Email cho Đạt</a>
        </div>

        <div class="profile-card card-linh">
            <img src="https://ui-avatars.com/api/?name=Duc+Linh&background=fbbf24&color=fff" alt="Lê Đức Linh" class="avatar">
            <h2>Lê Đức Linh</h2>
            <span class="phone">📞 0123456789</span>
            
            <p class="section-title">Sở thích & Công việc</p>
            <div class="tags">
                <span class="tag">⚽ Football</span>
                <span class="tag">📐 Design</span>
                <span class="tag">⚙️ Kỹ thuật</span>
            </div>
            
            <a href="mailto:leduclinh@gmail.com" class="btn-mail">Gửi Email cho Linh</a>
        </div>

    </div>

</body>
</html>
