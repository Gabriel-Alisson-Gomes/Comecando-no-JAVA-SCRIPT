const readline = require("readline");

const entrada = readline.createInterface({
  input: process.stdin,
  output: process.stdout
});

entrada.question("Digite seu nome: ", function(nome) {
    entrada.question("Digite sua idade: ", function(idade) {
        entrada.question("Digite seu curso: ", function(curso) {
            console.log(" === CADASTRO SEPEX ===");
            console.log("Nome: " + nome);
            console.log("Idade: " + idade);
            console.log("Curso: " + curso);
            entrada.close();
        });
    });
});
