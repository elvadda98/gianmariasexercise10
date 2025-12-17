<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vocabulary Exercise: Daily Life & Actions</title>
    <style>
        :root {
            --primary-color: #008080;
            --secondary-color: #20b2aa;
            --accent-color: #3cb371;
            --light-bg: #f0fff0;
            --dark-text: #333;
            --success-color: #28a745;
            --error-color: #dc3545;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0; padding: 0;
            background-color: var(--light-bg);
            color: var(--dark-text);
            line-height: 1.6;
        }

        header {
            background-color: var(--primary-color);
            color: white;
            padding: 15px 20px;
            text-align: center;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            position: relative;
        }

        .score-display {
            position: absolute;
            top: 15px; right: 20px;
            font-weight: bold;
            background-color: rgba(255, 255, 255, 0.2);
            padding: 5px 10px; border-radius: 5px;
        }

        .container {
            max-width: 1000px;
            margin: 20px auto;
            padding: 0 15px;
        }

        .nav-buttons {
            display: flex; justify-content: center;
            gap: 10px; margin-bottom: 20px; flex-wrap: wrap; 
        }

        .nav-button {
            padding: 10px 15px; border: none; border-radius: 8px;
            cursor: pointer; background-color: var(--secondary-color);
            color: white; font-weight: bold; flex-grow: 1; min-width: 150px;
        }

        .nav-button.active { background-color: var(--primary-color); }

        .exercise-section {
            background-color: white; padding: 25px;
            border-radius: 12px; box-shadow: 0 6px 15px rgba(0, 0, 0, 0.1);
            margin-bottom: 20px;
        }

        h2 { color: var(--primary-color); border-bottom: 3px solid var(--secondary-color); padding-bottom: 10px; }

        .vocab-item { display: flex; padding: 15px 0; border-bottom: 1px dashed #ccc; }
        .word-col { flex: 0 0 180px; font-size: 1.1em; font-weight: bold; color: var(--primary-color); }
        .details-col { flex: 1; }

        .word-bank { display: flex; flex-wrap: wrap; gap: 10px; padding: 15px; margin-bottom: 20px; border-radius: 8px; background: linear-gradient(45deg, var(--secondary-color), var(--accent-color)); }
        .word-bank-item { background: white; padding: 5px 10px; border-radius: 5px; font-weight: bold; }

        .gap-sentence { margin-bottom: 15px; padding: 10px; border-left: 5px solid var(--secondary-color); background: #f9f9f9; }
        .gap-input { width: 140px; padding: 5px; border: 2px solid #ccc; border-radius: 4px; text-align: center; }

        .matching-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; }
        .match-item { padding: 12px; border: 2px solid #ddd; border-radius: 8px; cursor: pointer; }
        .matched { background-color: var(--success-color) !important; color: white !important; }

        .mic-btn { background: var(--primary-color); color: white; border: none; padding: 8px; border-radius: 50%; cursor: pointer; }
    </style>
</head>
<body>

    <header>
        <h1>English Vocabulary Interactive Practice</h1>
        <div class="score-display">Score: <span id="current-score">0</span> / 18</div>
    </header>

    <div class="container">
        <div class="nav-buttons">
            <button class="nav-button active" onclick="showSection('vocab-list-section', this)">1. 📚 Vocabulary List</button>
            <button class="nav-button" onclick="showSection('writing-gaps-section', this)">2. ✍️ Fill in Gaps</button>
            <button class="nav-button" onclick="showSection('matching-section', this)">3. 🔗 Match Definitions</button>
            <button class="nav-button" onclick="showSection('pronunciation-section', this)">4. 🗣️ Pronunciation</button>
        </div>

        <div id="vocab-list-section" class="exercise-section">
            <h2>📚 Vocabulary List</h2>
            <div id="vocab-list-content"></div>
        </div>

        <div id="writing-gaps-section" class="exercise-section" style="display: none;">
            <h2>✍️ Fill in the Gaps (Writing)</h2>
            <div class="word-bank" id="writing-word-bank"></div>
            <div id="writing-gaps-content"></div>
            <button onclick="checkWritingGaps()" style="background: var(--success-color); color: white; border: none; padding: 10px 20px; border-radius: 5px; cursor: pointer;">Check Answers</button>
        </div>

        <div id="matching-section" class="exercise-section" style="display: none;">
            <h2>🔗 Match Definitions</h2>
            <div class="matching-grid" id="matching-grid"></div>
        </div>

        <div id="pronunciation-section" class="exercise-section" style="display: none;">
            <h2>🗣️ Pronunciation Practice</h2>
            <div id="pronunciation-content"></div>
        </div>
    </div>

    <script>
        const vocabData = [
            {
                word: "pleasurable",
                context: "feeling/experience",
                meaning: "Something that gives you a feeling of satisfaction or enjoyment.",
                example: "It was a very **pleasurable** afternoon spent in the garden.",
                writingSentence: "Reading a good book by the fireplace is a truly **___** experience.",
                definition: "Giving a sense of enjoyment or satisfaction.",
                pronSentence: "The music made the evening very **___**."
            },
            {
                word: "landlord",
                context: "housing/property",
                meaning: "A person who rents out land, a building, or an apartment to a tenant.",
                example: "Our **landlord** is coming over tomorrow to fix the leaky sink.",
                writingSentence: "If the heater breaks, you should call your **___** immediately.",
                definition: "A person who owns property and receives rent from others.",
                pronSentence: "The **___** signed the new lease agreement."
            },
            {
                word: "throw away",
                context: "disposing of items",
                meaning: "To get rid of something that you no longer want or need.",
                example: "Don't **throw away** those old magazines; I want to read them later.",
                writingSentence: "I need to **___** these old shoes; they are completely worn out.",
                definition: "To discard something as useless or unwanted.",
                pronSentence: "Please **___** your trash after the picnic."
            },
            {
                word: "health",
                context: "well-being",
                meaning: "The state of being free from illness or injury.",
                example: "Eating vegetables and sleeping well are vital for your long-term **health**.",
                writingSentence: "Public **___** officials are encouraging everyone to get vaccinated.",
                definition: "The overall condition of a person's body or mind.",
                pronSentence: "Your **___** is your most important asset."
            },
            {
                word: "speed-up",
                context: "efficiency/acceleration",
                meaning: "To make something move or happen faster.",
                example: "We need to **speed-up** the production process to meet the deadline.",
                writingSentence: "Using a new computer will definitely **___** your video editing work.",
                definition: "To increase the rate of speed or progress of something.",
                pronSentence: "Can we **___** the meeting a little bit?"
            },
            {
                word: "won't",
                context: "future negative",
                meaning: "The contraction of 'will not', used to express a negative future action or refusal.",
                example: "I **won't** be able to attend the party because I have to work late.",
                writingSentence: "If it rains tomorrow, we **___** go to the beach.",
                definition: "The short form of 'will not'.",
                pronSentence: "They **___** arrive until after midnight."
            }
        ];

        let score = 0;
        let writingResults = new Array(vocabData.length).fill(false);
        let matchResults = new Array(vocabData.length).fill(false);
        let pronResults = new Array(vocabData.length).fill(false);

        function showSection(id, btn) {
            document.querySelectorAll('.exercise-section').forEach(s => s.style.display = 'none');
            document.getElementById(id).style.display = 'block';
            document.querySelectorAll('.nav-button').forEach(b => b.classList.remove('active'));
            btn.classList.add('active');
        }

        function setup() {
            const list = document.getElementById('vocab-list-content');
            list.innerHTML = vocabData.map(i => `
                <div class="vocab-item">
                    <div class="word-col">${i.word}</div>
                    <div class="details-col">
                        <span style="font-style:italic; color: #3cb371;">(${i.context})</span>
                        <p>${i.meaning}<br><small>Example: ${i.example}</small></p>
                    </div>
                </div>
            `).join('');

            const bank = document.getElementById('writing-word-bank');
            bank.innerHTML = vocabData.map(i => `<div class="word-bank-item">${i.word}</div>`).join('');
            const gaps = document.getElementById('writing-gaps-content');
            gaps.innerHTML = vocabData.map((i, idx) => {
                const parts = i.writingSentence.split('___');
                return `<div class="gap-sentence">${parts[0]}<input type="text" class="gap-input" data-idx="${idx}" data-ans="${i.word.toLowerCase()}">${parts[1]}<span id="fb-${idx}"></span></div>`;
            }).join('');

            const grid = document.getElementById('matching-grid');
            const words = vocabData.map((i, idx) => ({t: i.word, id: idx, type: 'w'}));
            const defs = vocabData.map((i, idx) => ({t: i.definition, id: idx, type: 'd'}));
            const items = [...words, ...defs].sort(() => Math.random() - 0.5);
            grid.innerHTML = items.map(i => `<div class="match-item" data-id="${i.id}" data-type="${i.type}" onclick="handleMatch(this)">${i.t}</div>`).join('');

            const pron = document.getElementById('pronunciation-content');
            pron.innerHTML = vocabData.map((i, idx) => `
                <div class="gap-sentence">
                    ${i.pronSentence.replace(i.word, '_____')} 
                    <button class="mic-btn" onclick="testPron('${i.word}', ${idx})">🎤</button>
                    <span id="pron-fb-${idx}">Click to say "${i.word}"</span>
                </div>
            `).join('');
        }

        function checkWritingGaps() {
            document.querySelectorAll('.gap-input').forEach(input => {
                const idx = input.dataset.idx;
                const normalizedAns = input.dataset.ans.replace('-', '').replace(' ', '');
                const normalizedVal = input.value.trim().toLowerCase().replace('-', '').replace(' ', '');
                
                if (normalizedVal === normalizedAns) {
                    writingResults[idx] = true;
                    document.getElementById(`fb-${idx}`).textContent = " ✅";
                } else {
                    document.getElementById(`fb-${idx}`).textContent = " ❌";
                }
            });
            updateScore();
        }

        let selected = null;
        function handleMatch(el) {
            if (el.classList.contains('matched')) return;
            if (!selected) {
                selected = el; el.style.background = '#c8e6c9';
            } else {
                if (selected.dataset.id === el.dataset.id && selected.dataset.type !== el.dataset.type) {
                    selected.classList.add('matched'); el.classList.add('matched');
                    matchResults[el.dataset.id] = true; updateScore();
                }
                selected.style.background = ''; selected = null;
            }
        }

        function testPron(word, idx) {
            const rec = new (window.SpeechRecognition || window.webkitSpeechRecognition)();
            rec.lang = 'en-US';
            rec.start();
            rec.onresult = (e) => {
                const say = e.results[0][0].transcript.toLowerCase();
                // Match word even if spoken with or without hyphens/spaces
                if (say.includes(word.toLowerCase().replace('-', ' '))) {
                    document.getElementById(`pron-fb-${idx}`).textContent = "✅ Correct!";
                    pronResults[idx] = true; updateScore();
                } else {
                    document.getElementById(`pron-fb-${idx}`).textContent = `❌ Heard: "${say}"`;
                }
            };
        }

        function updateScore() {
            const s = writingResults.filter(x => x).length + matchResults.filter(x => x).length + pronResults.filter(x => x).length;
            document.getElementById('current-score').textContent = s;
        }

        window.onload = setup;
    </script>
</body>
</html>
