# São Paulo Vazia

**Os prédios abandonados que poderiam abrigar quem vive nas ruas**

Uma narrativa imersiva sobre a solidão urbana de São Paulo e a crise habitacional da maior cidade do Brasil.

## Acesse o Projeto

**[sao-paulo-vazia.onrender.com](https://sao-paulo-vazia.onrender.com)** *(em breve)*

## Sobre o Projeto

São Paulo vive um paradoxo: enquanto mais de **80 mil pessoas** dormem nas ruas, cerca de **588 mil imóveis** permanecem vazios na cidade. O número de domicílios desocupados é aproximadamente sete vezes maior que a população em situação de rua.

Este projeto cria uma experiência imersiva onde o usuário pode:
- Visualizar imóveis abandonados notificados pela Prefeitura de São Paulo
- Ver estimativas geradas por IA sobre quantas pessoas poderiam ser acolhidas em cada prédio
- Explorar um mapa interativo com a localização dos imóveis

## Conceito

Para que o problema da moradia em São Paulo deixe de ser tratado apenas como uma estatística, criamos uma narrativa visual que humaniza os dados. Cada prédio abandonado representa uma oportunidade perdida de acolher pessoas vulneráveis.

O projeto analisa 9 endereços de imóveis não utilizados, que foram notificados pela Prefeitura por descumprirem a função social da propriedade.

## Tecnologias Utilizadas

| Tecnologia | Uso |
|------------|-----|
| **HTML5/CSS3/JavaScript** | Frontend da narrativa imersiva |
| **Flask** | Backend Python para servir a aplicação |
| **API Google Maps** | Coleta automatizada de imagens de mais de 200 endereços |
| **Claude 3 Opus (Anthropic)** | Análise das imagens e estimativa de capacidade habitacional |
| **Google Maps Embed** | Mapa interativo com localização dos imóveis |

### Uso de Inteligência Artificial

As imagens dos prédios foram analisadas pelo modelo Claude 3 Opus via API da Anthropic. O modelo recebeu o seguinte prompt para cada imagem:

> *"Analise esta imagem e me dê uma estimativa fundamentada de quantas pessoas em situação de rua poderiam ser abrigadas neste imóvel abandonado. Considere: área total aproximada, número de andares, necessidade de reparos, espaço para dormitórios e áreas comuns, questões de segurança e habitabilidade."*

## Estrutura do Projeto

```
narrativas-imersivas/
├── São Paulo Vazia.html    # Página principal da narrativa
├── app.py                  # Servidor Flask
├── requirements.txt        # Dependências Python
├── fotos/                  # Imagens dos prédios analisados
│   ├── alameda-ribeiro-da-silva-910.jpeg
│   ├── barao-de-iguape-360.jpeg
│   ├── henrique-schauman-215.jpeg
│   ├── libero-badaro-583.jpeg
│   ├── praca-marechal-deodoro-171.jpeg
│   ├── prestes-maia-913.jpeg
│   ├── quirino-de-andrade-45.jpeg
│   ├── roberto-simosen-22.jpeg
│   └── vinte-e-cinco-de-marco-197.jpeg
└── README.md
```

## Como Executar Localmente

```bash
# Clone o repositório
git clone https://github.com/labintrieri/narrativas-imersivas.git
cd narrativas-imersivas

# Instale as dependências
pip install -r requirements.txt

# Execute a aplicação
python app.py
```

Acesse `http://localhost:5000` no navegador.

## Deploy

O projeto está configurado para deploy no **Render**:

1. Conecte o repositório no [Render](https://render.com)
2. Crie um novo **Web Service**
3. Configure:
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `gunicorn app:app`
4. Deploy automático

## Contexto Acadêmico

Trabalho final da disciplina **Narrativas Imersivas e Tecnologias Emergentes** do Master em Jornalismo de Dados do [Insper](https://www.insper.edu.br/).

## Fontes de Dados

- [Observatório Brasileiro de Políticas Públicas com a População em Situação de Rua (OBPopRua)](https://obfrua.ufmg.br/)
- [Prefeitura de São Paulo - Imóveis notificados por função social](https://www.prefeitura.sp.gov.br/)
- [Associação Brasileira de Incorporadoras Imobiliárias (Abrainc)](https://www.abrainc.org.br/)

## Licença

Este projeto foi desenvolvido para fins educacionais.

---

*Desenvolvido com dados reais e inteligência artificial para contar histórias que importam.*
