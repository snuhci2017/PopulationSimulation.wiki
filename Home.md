Welcome to the PopulationSimulation wiki!



## data (from Factor side to Population side)

a dictionary with
  - key of **Age Range** and
  - value of **dictionary of num, ecorate, childrate**
    - num is a number of population (K)
    - ecorate is a number of economic-active people per a number of economic-nonactive people
    - childrate is a number of children per a family

for example,

data = {

  '0-9': {'num': 45, 'ecorate': 0.01, 'childrate': 0},

  '10s': { ... },

  '20s': { ... },

  '30s': { ... },

  '40s': { ... },

  '50s': { ... },

  '60s': { ... },

  'Up to 70s': {'num': 32, 'ecorate': 0.2, 'childrate': 4.5}

}
