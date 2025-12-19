# Desenvolvendo-Site-Javascript
Treinamento de Javascript DIO
const btn = document.getElementById('convert-btn');
const resultText = document.getElementById('result');
const updateTime = document.getElementById('update-time');

async function convertCurrency() {
    const amount = document.getElementById('amount').value;
    
    // Usando uma API pública e gratuita de taxas de câmbio
    const url = "https://economia.awesomeapi.com.br/last/USD-BRL";

    try {
        const response = await fetch(url);
        const data = await response.json();
        
        const rate = data.USDBRL.bid;
        const total = (amount * rate).toFixed(2);
        const date = new Date(data.USDBRL.create_date).toLocaleString('pt-BR');

        resultText.innerText = `R$ ${total.replace('.', ',')}`;
        updateTime.innerText = `Última atualização: ${date}`;
        
    } catch (error) {
        resultText.innerText = "Erro ao buscar dados";
        console.error("Erro na API:", error);
    }
}

btn.addEventListener('click', convertCurrency);

// Converter automaticamente ao carregar
window.onload = convertCurrency;
