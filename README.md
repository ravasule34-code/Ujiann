<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Elite Compact Exam</title>
    <link href="https://fonts.googleapis.com/css2?family=Marcellus&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --gold: #d4af37;
            --bg-dark: #0d0d0d;
            --glass: rgba(255, 255, 255, 0.05);
            --border: rgba(212, 175, 55, 0.2);
            --correct: #10b981;
            --wrong: #ef4444;
        }

        * { box-sizing: border-box; margin: 0; padding: 0; }

        body {
            font-family: 'Poppins', sans-serif;
            background-color: var(--bg-dark);
            background-image: radial-gradient(circle at 50% 50%, #1a1a1a 0%, #050505 100%);
            color: #fff;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .compact-card {
            background: var(--glass);
            backdrop-filter: blur(15px);
            -webkit-backdrop-filter: blur(15px);
            border: 1px solid var(--border);
            border-radius: 20px;
            padding: 30px;
            width: 100%;
            max-width: 400px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.6);
            text-align: center;
        }

        h1 {
            font-family: 'Marcellus', serif;
            font-size: 20px;
            letter-spacing: 3px;
            color: var(--gold);
            margin-bottom: 25px;
            text-transform: uppercase;
        }

        input[type="text"] {
            width: 100%; padding: 12px; background: rgba(255,255,255,0.03);
            border: 1px solid var(--border); border-radius: 10px;
            color: #fff; text-align: center; font-size: 14px; margin-bottom: 20px;
        }

        .btn-gold {
            background: var(--gold); color: #000; border: none; padding: 12px 25px;
            border-radius: 30px; font-weight: 600; font-size: 13px; cursor: pointer;
            text-transform: uppercase; width: 100%;
        }

        .q-text { font-size: 18px; margin-bottom: 25px; line-height: 1.4; }
        
        .option {
            background: rgba(255,255,255,0.02); border: 1px solid var(--border);
            padding: 12px 15px; border-radius: 10px; cursor: pointer; font-size: 14px;
            text-align: left; margin-bottom: 10px; transition: 0.2s;
        }
        .option:hover { background: rgba(212,175,55,0.1); border-color: var(--gold); }

        .correct-ans { background: var(--correct) !important; border-color: #fff !important; }
        .wrong-ans { background: var(--wrong) !important; border-color: #fff !important; }

        .leaderboard {
            margin-top: 20px; text-align: left; background: rgba(0,0,0,0.3);
            border-radius: 15px; padding: 15px; border: 1px solid var(--border);
        }
        .leader-scroll { max-height: 150px; overflow-y: auto; margin-top: 10px; }
        .leader-item {
            display: flex; justify-content: space-between; padding: 8px 5px;
            border-bottom: 1px solid rgba(255,255,255,0.05); font-size: 12px;
        }
        
        .hide { display: none; }
    </style>
</head>
<body>

    <div class="compact-card">
        <h1 id="title-ui">Elite Exam</h1>

        <div id="page-start">
            <input type="text" id="user-name" placeholder="NAMA ANDA">
            <button class="btn-gold" onclick="startQuiz()">MULAI</button>
        </div>

        <div id="page-quiz" class="hide">
            <div id="q-text" class="q-text">Loading...</div>
            <div id="options-grid"></div>
        </div>

        <div id="page-result" class="hide">
            <p style="font-size: 12px; opacity: 0.6;">SKOR ANDA</p>
            <h2 id="final-score" style="font-size: 50px; color: var(--gold);">0</h2>
            
            <div class="leaderboard">
                <p style="font-size: 11px; color: var(--gold); text-align: center;">RANKING TERDAFTAR</p>
                <div id="leader-list" class="leader-scroll"></div>
            </div>
            <button class="btn-gold" style="margin-top: 20px;" onclick="location.reload()">ULANGI</button>
        </div>
    </div>

<script>
    const database = [
        { q: "Siapa orang terjomok di dunia?", a: ["mas amba", "amba tukam", "mas rusdi", "..."], c: 0 },
        { q: "Indonesia negara?", a: ["mundur", "stuck", "maju", "jatoh"], c: 0 },
        { q: "Siapa manusia tergantenk di dunia?", a: ["rava", "adit", "sopo", "jarwo"], c: 0 },
        { q: "Siapa manusia tercantik?", a: ["nisa", "rara", "regina", "asih"], c: 2 },
        { q: "Siapa nama admin?", a: ["rava", "rina", "rani", "ijat"], c: 0 },
        { q: "Siapa orang tercantik?", a: ["regina!", "regina!", "jelas regina"], c: [0, 1, 2] }
    ];

    let state = { current: 0, score: 0, name: "", locked: false };

    function startQuiz() {
        state.name = document.getElementById('user-name').value;
        if(!state.name) return alert("Isi nama dulu bos!");
        document.getElementById('page-start').classList.add('hide');
        document.getElementById('page-quiz').classList.remove('hide');
        loadQuestion();
    }

    function loadQuestion() {
        state.locked = false;
        const qData = database[state.current];
        document.getElementById('q-text').innerText = qData.q;
        const grid = document.getElementById('options-grid');
        grid.innerHTML = "";
        
        qData.a.forEach((txt, i) => {
            const div = document.createElement('div');
            div.className = 'option';
            div.innerText = txt;
            div.onclick = () => check(i, div);
            grid.appendChild(div);
        });
    }

    function check(idx, el) {
        if(state.locked) return;
        state.locked = true;

        const correct = database[state.current].c;
        const isCorrect = Array.isArray(correct) ? correct.includes(idx) : idx === correct;

        if(isCorrect) {
            state.score += 5;
            el.classList.add('correct-ans');
        } else {
            el.classList.add('wrong-ans');
            const target = Array.isArray(correct) ? correct[0] : correct;
            document.querySelectorAll('.option')[target].classList.add('correct-ans');
        }

        setTimeout(() => {
            state.current++;
            if(state.current < database.length) loadQuestion();
            else finish();
        }, 1000);
    }

    function finish() {
        document.getElementById('page-quiz').classList.add('hide');
        document.getElementById('page-result').classList.remove('hide');
        document.getElementById('final-score').innerText = state.score;

        let records = JSON.parse(localStorage.getItem('rank_list')) || [];
        records.push({n: state.name, s: state.score});
        records.sort((a,b) => b.s - a.s);
        localStorage.setItem('rank_list', JSON.stringify(records));

        const list = document.getElementById('leader-list');
        list.innerHTML = "";
        records.forEach((item, index) => {
            list.innerHTML += `<div class="leader-item"><span>${index+1}. ${item.n}</span> <b>${item.s}</b></div>`;
        });
    }
</script>
</body>
</html>
