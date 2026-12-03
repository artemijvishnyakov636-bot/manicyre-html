* { margin: 0; padding: 0; box-sizing: border-box; }
body { font-family: 'Montserrat', sans-serif; line-height: 1.6; color: #333; background-color: #fffafb; scroll-behavior: smooth; }

/* ШАПКА - ТЕПЕРЬ БЕЗ ОШИБОК */
header { 
    background: #fff; 
    padding: 15px 0; 
    box-shadow: 0 2px 10px rgba(0,0,0,0.05); 
    position: sticky; 
    top: 0; 
    z-index: 1000; 
}

.container { 
    max-width: 1200px; 
    margin: 0 auto; 
    padding: 0 20px; 
}

.header-flex {
    display: flex;
    justify-content: space-between; /* Лого слева, Навигация справа */
    align-items: center;
}

.logo { 
    font-weight: 600; 
    font-size: 1.2rem; 
    letter-spacing: 1px; 
    color: #ff8da1; 
}

nav ul { 
    display: flex; 
    list-style: none; 
    gap: 15px; 
}

nav ul li a { 
    text-decoration: none; 
    color: #555; 
    font-weight: 400; 
    font-size: 0.75rem; /* Чуть меньше для мобилок */
    text-transform: uppercase; 
    transition: 0.3s; 
}

nav ul li a:hover { color: #ff8da1; }

/* HERO SECTION */
.hero { 
    height: 80vh; 
    display: flex; 
    flex-direction: column; 
    justify-content: center; 
    align-items: center; 
    text-align: center; 
    background: linear-gradient(rgba(255,255,255,0.4), rgba(255,255,255,0.4)), url('https://images.unsplash.com/photo-1604654894610-df63bc536371?auto=format&fit=crop&w=1350&q=80'); 
    background-size: cover; 
    background-position: center; 
    padding: 20px;
}

.hero h1 { font-size: 2rem; margin-bottom: 1rem; color: #4a4a4a; }
.hero p { font-size: 1rem; margin-bottom: 2rem; max-width: 400px; }

.btn { 
    display: inline-block; 
    padding: 14px 25px; 
    background-color: #ffb6c1; 
    color: white; 
    text-decoration: none; 
    border-radius: 35px; 
    font-weight: 600; 
    font-size: 0.9rem;
    transition: 0.3s; 
}

/* SERVICES */
section { padding: 60px 0; }
.section-title { text-align: center; font-size: 1.6rem; margin-bottom: 40px; position: relative; }
.section-title::after { 
    content: ''; 
    display: block; 
    width: 50px; 
    height: 3px; 
    background: #ffb6c1; 
    margin: 10px auto 0; 
}

.service-grid { 
    display: grid; 
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); 
    gap: 20px; 
}

.service-card { 
    background: white; 
    padding: 30px; 
    border-radius: 15px; 
    text-align: center; 
    box-shadow: 0 5px 15px rgba(0,0,0,0.05); 
}

.price { font-weight: 600; color: #ff8da1; margin-top: 15px; }

/* GALLERY */
.gallery-grid { 
    display: grid; 
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); 
    gap: 10px; 
}

.gallery-item img { 
    width: 100%; 
    height: 200px; 
    object-fit: cover; 
    border-radius: 10px; 
}

/* CONTACT SECTION */
.contact { background: #fff; }
.contact-info { 
    text-align: center; 
    font-size: 1.1rem; 
    line-height: 2;
}

/* FOOTER */
footer { text-align: center; padding: 30px 0; background: #fdf2f4; font-size: 0.8rem; color: #888; }

/* АДАПТИВНОСТЬ (ДЛЯ ТЕЛЕФОНА) */
@media (max-width: 600px) {
    .header-flex {
        flex-direction: column; /* Лого сверху, меню снизу */
        gap: 12px;
    }

    nav ul {
        gap: 10px;
    }

    nav ul li a {
        font-size: 0.65rem;
    }

    .hero h1 { font-size: 1.6rem; }
    .hero p { font-size: 0.9rem; }
}