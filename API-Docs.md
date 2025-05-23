<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documentação da API – AccountController</h1>
<blockquote>
<p><strong>Base URL:</strong> <code inline="">http://localhost:8080/accounts</code></p>
<p>Todas as respostas são em <strong>JSON</strong> e seguem os padrões de códigos HTTP descritos em cada endpoint.</p>
</blockquote>
<hr>
<h2>Modelos</h2>
<h3>Account (resposta)</h3>

Campo | Tipo | Descrição
-- | -- | --
id | Long | Identificador único da conta
number | Long | Número da conta (único)
balance | Double | Saldo atual da conta


<p><strong>cURL</strong></p>
<pre><code class="language-bash">curl -X PUT http://localhost:8080/accounts/transfer \
     -H "Content-Type: application/json" \
     -d '{"originAccountNumber":1,"targetAccountNumber":2,"amount":40}'
</code></pre>
<hr>
<h2>Teste de Fluxo Completo (Smoke Test)</h2>
<p>Siga os passos abaixo para validar todo o ciclo de vida de uma conta em menos de um minuto.</p>
<pre><code class="language-bash">

# 1. Criar contas
## 1.1. Criar conta normal
ACC1=$(curl -X POST http://localhost:8080/accounts/request \
     -H "Content-Type: application/json" \
     -d '{"type":"normal"}')

## 1.2. Criar conta bônus
ACC2=$(curl -X POST http://localhost:8080/accounts/request \
     -H "Content-Type: application/json" \
     -d '{"type":"bonus"}')

## 1.3. Criar conta poupança
ACC3=$(curl -X POST http://localhost:8080/accounts/request \
     -H "Content-Type: application/json" \
     -d '{"type":"poupanca"}')

echo "ACC1=$ACC1  ACC2=$ACC2  ACC3=$ACC3"

# 2. Creditar R$110,00 na conta 1 e R$200,00 na conta 3
curl -X PUT "http://localhost:8080/accounts/$ACC1/credit?amount=110"
curl -X PUT "http://localhost:8080/accounts/$ACC3/credit?amount=200"

# 3. Debitar R$10,00 na conta 1
curl -X PUT "http://localhost:8080/accounts/$ACC1/debit?amount=10"

# 4. Transferir R$40,00 da conta 1 para a conta 2
curl -X PUT http://localhost:8080/accounts/transfer \
     -H "Content-Type: application/json" \
     -d '{"originAccountNumber":'"$ACC1"',"targetAccountNumber":'"$ACC2"',"amount":40}'

# 5. Render 10.5% na poupança
curl -X PUT "http://localhost:8080/accounts/$ACC3/credit?tax=10.5"

# 6. Verificar saldos
curl -X GET http://localhost:8080/accounts/$ACC1/balance  # Esperado: 60
curl -X GET http://localhost:8080/accounts/$ACC2/balance  # Esperado: 40
curl -X GET http://localhost:8080/accounts/$ACC3/balance  # Esperado: 211
</code></pre>
<p>Caso deseje testar cenários de erro:</p>
<ul>
<li>
<p><strong>Saldo insuficiente:</strong> tente debitar um valor maior que o saldo.</p>
</li>
<li>
<p><strong>Conta inexistente:</strong> use um ID inexistente (ex.: 9999) em qualquer operação.</p>
</li>
<li>
<p><strong>Valor inválido:</strong> envie <code inline="">amount=0</code> ou negativo.</p>
</li>
</ul>
<hr>
</body></html><!--EndFragment-->
</body>
</html>