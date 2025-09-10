<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Login - HelpingHand</title>
  <style>
    body { font-family: Arial, sans-serif; background: #f5f5f5; text-align: center; padding-top: 50px; }
    form { background: white; padding: 20px; display: inline-block; border-radius: 8px; box-shadow: 0 0 10px rgba(0,0,0,0.1); }
    input { display: block; margin: 10px auto; padding: 10px; width: 80%; }
    button { background: #4CAF50; color: white; border: none; padding: 10px 20px; cursor: pointer; border-radius: 5px; }
    button:hover { background: #45a049; }
  </style>
</head>
<body>

  <h2>Login - HelpingHand</h2>
  <form onsubmit="return fazerLogin(event)">
    <input type="email" id="email" placeholder="E-mail" required>
    <input type="password" id="senha" placeholder="Senha" required>
    <button type="submit">Entrar</button>
  </form>

  <script>
    function fazerLogin(event) {
      event.preventDefault(); // evita recarregar a página

      const email = document.getElementById('email').value.trim();
      const senha = document.getElementById('senha').value.trim();

      if (email === "" || senha === "") {
        alert("Por favor, preencha todos os campos.");
        return false;
      }

      // Aqui você poderia adicionar validação real de login.
      // Por enquanto, apenas abre o painel:
      window.open('painel.html', '_blank'); 
      return false;
    }
  </script>

</body>
</html>
