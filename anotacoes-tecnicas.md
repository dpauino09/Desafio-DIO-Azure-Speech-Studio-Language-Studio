# 🛠️ Anotações Técnicas – Laboratório Azure Speech & Language Studio

## 🎙️ Azure Speech Studio

### 🔹 Reconhecimento de Fala
- Testei a conversão de áudio em texto usando o recurso de Speech-to-Text.
- Resultado: transcrição precisa com suporte a múltiplos idiomas.
- Observação: é possível ajustar o modelo para melhorar a acurácia em contextos específicos.

### 🔹 Texto para Fala (Text-to-Speech)
- Experimentei diferentes vozes e estilos de fala.
- Recursos testados:
  - Voz neural
  - Controle de velocidade e entonação
- Observação: ideal para criar assistentes virtuais e audiodescrição.

### 🔹 Tradução de Fala
- Tradução simultânea de áudio para outro idioma.
- Testei português → inglês e inglês → espanhol.
- Observação: útil para aplicações multilíngues e acessibilidade.

---

## 📄 Azure Language Studio

### 🔹 Detecção de Idioma
- Entrada: texto misto em português e inglês.
- Resultado: identificação correta do idioma predominante.

### 🔹 Extração de Frases-Chave
- Entrada: parágrafo sobre IA generativa.
- Resultado: termos como “modelos de linguagem”, “OpenAI”, “Azure” foram destacados.
- Observação: ótimo para sumarização e indexação de conteúdo.

### 🔹 Análise de Sentimento
- Entrada: comentários positivos e negativos.
- Resultado: classificação como positivo, negativo ou neutro com pontuação de confiança.
- Observação: útil para análise de feedback de usuários.

### 🔹 Detecção de Entidades
- Entrada: texto com nomes de empresas, locais e datas.
- Resultado: entidades reconhecidas e categorizadas (Organização, Local, Tempo).
- Observação: pode ser integrado a sistemas de busca inteligente.

---

## 🧪 Experimentos Complementares

- Testei integração entre Speech Studio e Language Studio:
  - Transcrevi áudio → analisei o texto transcrito com Language Studio.
- Ferramentas utilizadas:
  - Navegador Edge
  - Portal do Azure
  - Speech Studio Playground
  - Language Studio Dashboard

---

## 💡 Observações Finais

- Todos os testes foram realizados sem necessidade de código.
- As ferramentas são intuitivas e ideais para prototipagem rápida.
- Recomendo salvar capturas de tela dos resultados para referência futura.
