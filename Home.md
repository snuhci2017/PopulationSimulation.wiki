Welcome to the PopulationSimulation wiki!



## data (from Factor side to Population side)

a dictionary with
  - key of **Age Range** and
  - value of **dictionary of num, ecorate, nc0, nc1, nc2, nc3, nc4**
    - num is a number of population (K)
    - ecorate is a number of economic-active people per a number of economic-nonactive people
    - nci is a number (or a percentage) of people having i children

for example,

data = {

  '0-9': {'num': 45, 'ecorate': 0.01, 'nc0': 100, 'nc1': 0, 'nc2': 0, 'nc3': 0, 'nc4': 0},

  '10s': { ... },

  '20s': { ... },

  '30s': { ... },

  '40s': { ... },

  '50s': { ... },

  '60s': { ... },

  'Up to 70s': {'num': 32, 'ecorate': 0.2, 'nc0': 5, 'nc1': 10, 'nc2': 25, 'nc3': 30, 'nc4': 30}

}
