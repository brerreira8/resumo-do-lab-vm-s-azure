# resumo-do-lab-vm-s-azure

# CRIAÇÃO DE VM'S STEP BY STEP

* Em máquinas virtuais (Vm's) temos presets para facilitar a criação no dia a dia. (Atenção)
* Escolha da região (lembre do conceito de delay para a resposta).
* Escolha a zona de diponibilidade (cada zona = corresponde 1 ou mais datacenters, geralmente 3, com rede, refrigeração e energia independentes.
* Escolha a escalabilidade da sua aplicação, sendo flexível ou uniforme.
* Escolha a contagem de instâncias (lembre-se do conceito da black friday, + acessos = + processamento.
* Habilite a escalabilidade automática para alocação das intâncias conforme o uso.
* Ex: apartir de 80% de uso aumente 2 instâncias, abaixo de 40% de uso diminua 2 instâncias, lembre-se que uma boa prática é que a quantidade de instâncias que aumenta é a mesma que diminui, isso influencia no consumo mensal.
* Escolha o tamanho da máquina (disco).
* Habilite sua portas de entrada, acesso público vai contra as boas práticas de segurança.
* Habilite a exclusão do disco após exlcusão da VM, para não criar "discos órfãos".
* Ative o backup de disco.
* Crie sets para alertas de uso.
* Instale extensões para proteger suas Vm's, como por exemplo: Microsoft AntiMalware, procure outras na documentação oficial.
* Ao final o azure te mostra a estimativa por hora de custo.
