A modelagem dinâmica de um quadricóptero envolve a aplicação das leis de Newton para descrever as forças e momentos atuantes na aeronave. As principais forças consideradas são:

 - Força de Empuxo: Gerada pelas hélices, responsável por sustentar o drone no ar.
 - Força Gravitacional: Devido à massa do drone, atuando para baixo.
 - Forças Aerodinâmicas: Incluem arrasto e outras resistências ao movimento.
Os momentos de torque são gerados pela diferença de forças entre as hélices e pelos efeitos giroscópicos resultantes da rotação das hélices. A dinâmica rotacional é influenciada pelos momentos de inércia do drone e pelos torques aplicados.
<div align="center">
 <img src="https://github.com/user-attachments/assets/9eb70f2b-b0e4-4c89-9b68-578c5864b2be" width="45%">
 <p>Fonte: https://www.mdpi.com/2504-446X/6/2/36</p>
</div>

#TODO: Continuar documentação e revisar
Com base na imagem podemos usar a segunda lei de Newton aplicada no drone
#TODO: Formatacao
Fr = F1 + F2 + F3 + F4 - P = ma

E tambem para o caso do torque
#TODO: Formatacao
Tr = F1*b1 + F2*b2 + F3*b3 + F4*b4 = I alpha

Com isso podemos tomar prever os movimentos do drone com base nos resultados de Fr e Tr


#TODO: video referencia
https://www.youtube.com/watch?v=gWmJx6K9p9s
#TODO: material de referencia 2
https://medium.com/towards-data-science/demystifying-drone-dynamics-ee98b1ba882f