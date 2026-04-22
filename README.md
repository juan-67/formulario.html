# formulario.html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
<form>

        
        <h3>Informações básicas</h3>

        Nome completo:<br>
        <input type="text" name="nome"><br><br>

        E-mail:<br>
        <input type="email" name="email"><br><br>

        Senha:<br>
        <input type="password" name="senha"><br><br>


        
        <h3>Dados pessoais</h3>

        Data de nascimento:<br>
        <input type="date" name="data_nascimento"><br><br>

        Idade:<br>
        <input type="number" name="idade" min="0" max="120"><br><br>

        Cor favorita:<br>
        <input type="color" name="cor"><br><br>


       
        <h3>Preferências</h3>

        Gênero:<br>
        <input type="radio" name="genero" value="masculino"> Masculino<br>
        <input type="radio" name="genero" value="feminino"> Feminino<br>
        <input type="radio" name="genero" value="outro"> Outro<br><br>

        Interesses:<br>
        <input type="checkbox" name="interesse" value="esporte"> Esporte<br>
        <input type="checkbox" name="interesse" value="musica"> Música<br>
        <input type="checkbox" name="interesse" value="tecnologia"> Tecnologia<br>
        <input type="checkbox" name="interesse" value="arte"> Arte<br><br>


        
        <h3>Outros</h3>

        Upload de arquivo:<br>
        <input type="file" name="arquivo"><br><br>


      
        <input type="submit" value="Enviar">

    </form>



</body>
</html>
