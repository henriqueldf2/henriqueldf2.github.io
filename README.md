# henriqueldf2.github.io
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <style>
        body { font-family: 'Segoe UI', Arial, sans-serif; background-color: #1a1a1a; color: white; margin: 0; padding: 20px; display: flex; justify-content: center; }
        .card { background: #2b2b2b; border-radius: 12px; padding: 25px; box-shadow: 0 8px 20px rgba(0,0,0,0.5); border: 1px solid #444; width: 320px; text-align: center; }
        h2 { color: #e50914; margin-top: 0; margin-bottom: 20px; text-transform: uppercase; }
        select { width: 100%; padding: 12px; margin-bottom: 20px; border-radius: 8px; background: #333; color: white; border: 1px solid #555; font-size: 16px; cursor: pointer; outline: none; }
        #tela-filme { background: #1f1f1f; min-height: 280px; border-radius: 8px; padding: 15px; margin-bottom: 20px; display: flex; flex-direction: column; align-items: center; justify-content: center; border: 1px dashed #555; }
        #capa { width: 150px; border-radius: 8px; box-shadow: 0 4px 10px rgba(0,0,0,0.6); margin-bottom: 15px; display: none; }
        #titulo { font-size: 1.2rem; font-weight: bold; color: #fff; margin: 0 0 5px 0; }
        #detalhes { font-size: 0.9rem; color: #fabb05; margin: 0; display: none; }
        #mensagem { color: #aaa; font-size: 0.95rem; }
        button { background-color: #e50914; color: white; border: none; padding: 15px; width: 100%; border-radius: 8px; cursor: pointer; font-weight: bold; font-size: 16px; transition: 0.3s; }
        button:hover { background-color: #ff1e27; transform: scale(1.02); }
    </style>
</head>
<body>

<div class="card">
    <h2>CineSorte</h2>
    
    <select id="seletor-genero">
        <option value="acao">💥 Ação & Aventura</option>
        <option value="comedia">😂 Comédia</option>
        <option value="ficcao">👽 Ficção Científica</option>
        <option value="terror">👻 Terror</option>
        <option value="romance">❤️ Romance</option>
        <option value="drama">🎭 Drama</option>
        <option value="animacao">🎨 Animação</option>
        <option value="fantasia">🧙‍♂️ Fantasia</option>
        <option value="suspense">🔍 Suspense</option>
        <option value="documentario">🎥 Documentário</option>
    </select>
    
    <div id="tela-filme">
        <span id="mensagem">Escolha o gênero e faça o sorteio!</span>
        <img id="capa" src="" alt="Capa do Filme">
        <div id="titulo"></div>
        <div id="detalhes"></div>
    </div>
    
    <button onclick="sortear()">SORTEAR FILME</button>
</div>

<script>
    // Sua chave de API inserida aqui:
    const API_KEY = '8a30a63e';
    
    // Nosso "catálogo de códigos" do IMDb (tt...)
    const bancoDeIds = {
        acao: ['tt0133093', 'tt1392190', 'tt0172495', 'tt0468569', 'tt0095016', 'tt0120737', 'tt4154796'], // Matrix, Mad Max, Gladiador...
        comedia: ['tt0829482', 'tt1119646', 'tt0109686', 'tt0838283', 'tt0107120', 'tt0073486', 'tt0118715'], // Superbad, Se Beber Não Case...
        ficcao: ['tt0816692', 'tt1375666', 'tt0088763', 'tt0078748', 'tt1856101', 'tt0062622', 'tt0499549'], // Interestelar, A Origem, Avatar...
        terror: ['tt0081505', 'tt0070047', 'tt5052448', 'tt0054215', 'tt7736496', 'tt0450278', 'tt1502407'], // O Iluminado, Exorcista, Corra...
        romance: ['tt0120338', 'tt0332280', 'tt0414387', 'tt3783958', 'tt0034583', 'tt0108002', 'tt0120889'], // Titanic, Diário de uma Paixão...
        drama: ['tt0068646', 'tt0111161', 'tt0109830', 'tt0137523', 'tt0110912', 'tt0099685', 'tt0108052'], // O Poderoso Chefão, Forrest Gump...
        animacao: ['tt0114709', 'tt4633694', 'tt0110357', 'tt0245429', 'tt0126029', 'tt0432283', 'tt2948356'], // Toy Story, Aranhaverso, Rei Leão...
        fantasia: ['tt0120737', 'tt0241527', 'tt0457430', 'tt0032138', 'tt0093779', 'tt0116629', 'tt1201607'], // Senhor dos Anéis, Harry Potter...
        suspense: ['tt0114369', 'tt0102926', 'tt1130884', 'tt0443706', 'tt1392214', 'tt0114814', 'tt0482571'], // Seven, Silêncio dos Inocentes...
        documentario: ['tt7775622', 'tt5895028', 'tt12839988', 'tt7681902', 'tt1424432', 'tt0428441', 'tt1567437'] // Free Solo, Professor Polvo...
    };

    async function sortear() {
        const generoEscolhido = document.getElementById("seletor-genero").value;
        const listaDoGenero = bancoDeIds[generoEscolhido];
        
        // Pega um ID aleatório da lista do gênero escolhido
        const idSorteado = listaDoGenero[Math.floor(Math.random() * listaDoGenero.length)];
        
        // Atualiza a tela para o modo "Carregando"
        document.getElementById("mensagem").style.display = "none";
        document.getElementById("titulo").innerText = "Buscando dados na OMDb...";
        document.getElementById("capa").style.display = "none";
        document.getElementById("detalhes").style.display = "none";

        try {
            // Faz a comunicação com a API usando o código da peça (ID)
            const resposta = await fetch(`https://www.omdbapi.com/?i=${idSorteado}&apikey=${API_KEY}`);
            const dados = await resposta.json();

            // Mostra o resultado na tela
            document.getElementById("titulo").innerText = dados.Title;
            
            // Verifica se o filme tem poster disponível, se não, põe uma imagem genérica
            if(dados.Poster !== "N/A") {
                document.getElementById("capa").src = dados.Poster;
            } else {
                document.getElementById("capa").src = "https://via.placeholder.com/150x220?text=Sem+Capa";
            }
            
            document.getElementById("detalhes").innerText = `⭐ IMDb: ${dados.imdbRating} | 📅 ${dados.Year}`;
            
            document.getElementById("capa").style.display = "block";
            document.getElementById("detalhes").style.display = "block";
            
        } catch (erro) {
            document.getElementById("titulo").innerText = "Erro na conexão.";
        }
    }
</script>

</body>
</html>
