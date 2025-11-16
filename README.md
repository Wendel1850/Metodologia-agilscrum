# Metodologia-agilscrum
# Importe a biblioteca do Scrum
from scrum import Scrum

# Creat um objeto Scrum
scrum = Scrum()

# Defina as necessidades do produto
necessidades = ["Desenvolver um aplicativo móvel", "Criar um site de e-commerce"]

# Priorize as necessidades
priorizadas = scrum.priorize(necessidades)

# Creat um sprint
sprint = scrum.criar_sprint(priorizadas)

# Execute o sprint
scrum.executar_sprint(sprint)
