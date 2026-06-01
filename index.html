<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistema Bancário - Teste Caixa Preta</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css">

    <style>
        body {
            background: #f4f6f9;
            font-family: Arial, Helvetica, sans-serif;
        }

        .navbar {
            box-shadow: 0 2px 6px rgba(0,0,0,0.1);
        }

        .card {
            border: none;
            border-radius: 15px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
        }

        .card-header {
            border-radius: 15px 15px 0 0 !important;
            font-weight: bold;
        }

        .info-box {
            background: white;
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.08);
            text-align: center;
        }

        .info-box h5 {
            margin-top: 10px;
            font-size: 18px;
        }

        .resultado {
            min-height: 80px;
        }

        footer {
            margin-top: 40px;
            text-align: center;
            color: gray;
            padding: 15px;
        }
    </style>
</head>
<body>

<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
    <div class="container-fluid">
        <span class="navbar-brand">
            <i class="bi bi-bank"></i> Sistema Bancário
        </span>
    </div>
</nav>

<div class="container mt-5">

    <div class="row mb-4">

        <div class="col-md-4 mb-3">
            <div class="info-box">
                <i class="bi bi-wallet2 fs-1 text-primary"></i>
                <h5>Operações Bancárias</h5>
                <p>Depósito, saque e extrato</p>
            </div>
        </div>

        <div class="col-md-4 mb-3">
            <div class="info-box">
                <i class="bi bi-shield-lock fs-1 text-success"></i>
                <h5>Segurança</h5>
                <p>Validação de regras bancárias</p>
            </div>
        </div>

        <div class="col-md-4 mb-3">
            <div class="info-box">
                <i class="bi bi-receipt fs-1 text-danger"></i>
                <h5>Comprovantes</h5>
                <p>Emissão automática</p>
            </div>
        </div>

    </div>

    <div class="card">

        <div class="card-header bg-primary text-white">
            <i class="bi bi-cash-stack"></i>
            Realizar Saque
        </div>

        <div class="card-body">

            <div class="row">

                <div class="col-md-6 mb-3">
                    <label class="form-label">Número da Conta</label>
                    <input type="text" id="conta" class="form-control" placeholder="Digite o número da conta">
                </div>

                <div class="col-md-6 mb-3">
                    <label class="form-label">Titular</label>
                    <input type="text" id="titular" class="form-control" placeholder="Digite o nome do cliente">
                </div>

                <div class="col-md-4 mb-3">
                    <label class="form-label">Saldo Atual</label>
                    <input type="number" id="saldo" class="form-control" placeholder="Saldo">
                </div>

                <div class="col-md-4 mb-3">
                    <label class="form-label">Valor do Saque</label>
                    <input type="number" id="saque" class="form-control" placeholder="Valor do saque">
                </div>

                <div class="col-md-4 mb-3">
                    <label class="form-label">Status da Conta</label>
                    <select id="statusConta" class="form-select">
                        <option value="ativa">Conta Ativa</option>
                        <option value="encerrada">Conta Encerrada</option>
                    </select>
                </div>

            </div>

            <div class="d-grid gap-2">
                <button class="btn btn-success btn-lg" onclick="realizarSaque()">
                    <i class="bi bi-check-circle"></i>
                    Confirmar Saque
                </button>
            </div>

            <div id="resultado" class="resultado alert alert-secondary mt-4">
                Resultado da operação bancária.
            </div>

        </div>

    </div>

</div>

<footer>
    Sistema desenvolvido para testes de Caixa Preta - Qualidade e Testes de Software
</footer>

<script>

    function realizarSaque() {

        let conta = document.getElementById('conta').value;
        let titular = document.getElementById('titular').value;
        let saldo = parseFloat(document.getElementById('saldo').value);
        let saque = parseFloat(document.getElementById('saque').value);
        let statusConta = document.getElementById('statusConta').value;

        let resultado = document.getElementById('resultado');

        if (conta === '' || titular === '') {

            resultado.className = 'resultado alert alert-warning mt-4';
            resultado.innerHTML = 'Preencha todos os dados da conta.';
            return;
        }

        if (statusConta === 'encerrada') {

            resultado.className = 'resultado alert alert-danger mt-4';
            resultado.innerHTML = 'Conta encerrada. Operação não permitida.';
            return;
        }

        if (isNaN(saldo) || isNaN(saque)) {

            resultado.className = 'resultado alert alert-warning mt-4';
            resultado.innerHTML = 'Informe valores válidos.';
            return;
        }

        if (saque <= 0) {

            resultado.className = 'resultado alert alert-warning mt-4';
            resultado.innerHTML = 'O valor do saque deve ser maior que zero.';
            return;
        }

        if (saque <= saldo) {

            saldo = saldo - saque;

            let mensagem = `
                <strong>Operação realizada com sucesso.</strong><br>
                Cliente: ${titular}<br>
                Conta: ${conta}<br>
                Valor sacado: R$ ${saque.toFixed(2)}<br>
                Saldo restante: R$ ${saldo.toFixed(2)}
            `;

            if (saque > 1000) {
                mensagem += '<br><br><strong>Comprovante emitido automaticamente.</strong>';
            }

            resultado.className = 'resultado alert alert-success mt-4';
            resultado.innerHTML = mensagem;

        } else {

            resultado.className = 'resultado alert alert-danger mt-4';
            resultado.innerHTML = 'Saldo insuficiente para realizar a operação.';
        }
    }

</script>

</body>
</html>