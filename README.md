# GCAH

Protótipo para a passagem de plantão de uma equipe de enfermagem. A proposta é que a coordenação consiga distribuir o trabalho por turno e que cada profissional encontre as atividades atribuídas à sua função.

Projeto do 3º período da Una Contagem, desenvolvido na unidade curricular de Usabilidade, Desenvolvimento Web, Mobile e Jogos.

<img src="imagem/GCAH01.png" width="220" alt="Identidade visual do GCAH">

## Conhecer o protótipo

```sh
git clone https://github.com/LucasMKS/Projeto-GCAH.git
cd Projeto-GCAH
```

Abra [index.html](index.html) no navegador. O projeto usa HTML, CSS e JavaScript, sem servidor ou etapa de compilação.

Os dados para demonstração ficam em [script.js](script.js). Para experimentar os dois perfis, consulte `BuscarArrayLoginCoordenadores` e `BuscarArrayLogin`. O login é uma simulação no navegador. Use apenas dados fictícios.

- A [coordenação](SelecCoordenacao.html) consulta a [carga da equipe](CargaEquipeCord.html) e acessa a [manutenção das atividades](ManutencaoAtividades.html).
- A [equipe de enfermagem](SelecFuncionarios.html) acessa as [atividades do profissional](AtividadeDoUsuario.html). O protótipo diferencia manhã, tarde e noite.

[Licença Apache 2.0](LICENSE)
