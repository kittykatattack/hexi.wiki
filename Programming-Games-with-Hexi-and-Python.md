Using Hexi in Python

The purpose of this wiki is to introduce kids to game programming,  
using Python as main language.  
It is written in a very simple way, in order to be the most comprensible and not the more  
astute.   
Also, remember this script is in final translated to Javascript with Transcrypt, 
and so, don't be suprised to not be able to load standard modules.  
You can find the doc on Transcrypt here : [http://transcrypt.org/](http://transcrypt.org/)

To translate this script in Javascript :  
* Install Python 3.x
* Install Transcrypt  : _pip install transcrypt_ from command line
* Translate the script : _transcrypt your_script.py_ from commande line 

This script is the base for a memory game.  
It's by no mean complete. For now, it allows the comparison  
between two cells content

Todo : replace list of letters by list of Sprites in choices 

```python

# The cells content will be filled with the following values
# Le contenu des cellules seront remplies avec les valeurs suivantes
choices = ["A", "B", "C"]

def choose(liste):
    index = Math.floor(Math.random() * len(liste));
    return liste[index]

# Main Grid wich contents all the cells
# Grille principale contenant les cellules
class Grid:
    def __init__(self, game, rows=10,  cols=10):
        self.offset = 4
        self.game = game
        self.rows = rows
        self.cols = rows
        self.ligs = [[0 for i in range(self.rows)] for j in range(self.cols)]
        self.spr = [[0 for i in range(self.rows)] for j in range(self.cols)]

    def display(self):  
        num = 0
        for i in range(self.cols):
            for j in range(self.rows):
               rect = self.game.sprite("images/explorer.png")
               rect.x = j *(48  + self.offset ) + 16
               rect.y = i * (48  + self.offset ) + 14
               rect.num = num
               rect.content = choose(choices)
              
               rectb = self.game.rectangle(48, 48, "blue")
               rectb.x = j *(48  + self.offset )
               rectb.y = i * (48  + self.offset )  
               rectb.num = num
               
               self.ligs[i][j] = rectb
               self.spr[i][j] = rect

               num += 1
# Game Handler
# Gestion du Jeu                                     
class Memory:
    def __init__(self, width=512, height=512):
        self.game = hexi(width, height, self.setup)
        self.game.backgroundColor = "black"
        self.mouse = self.game.pointer
        self.mouse.tap = self.tap
        self.grid = Grid(self.game)
        self.curcell = None
        self.counter = -1
        self.comparator = []
        self.tapped = True

    def tap(self):
        self.tapped = True

    def setup(self):
        self.game.scaleToWindow("seaGreen")
        self.grid.display() 
        self.game.state = self.play

    def get_curcell(self):
        for i in range(self.grid.rows):
            for j in range(self.grid.cols):
                curcell = self.grid.ligs[i][j]
                if(self.game.hit(self.game.pointer, curcell)):
                    self.curcell = curcell      

    def inc_counter(self):
        self.counter += 1
        if self.counter > 1:
            self.counter = 0
            self.comparator = []

    def check_comparator(self):

        def resetcell(cells):
            def _reset():
                cells[0].alpha = 1
                cells[1].alpha = 1
            return _reset 

        if len(self.comparator) > 1:
            cella, cellb = self.comparator[0], self.comparator[1]
            if (cella.num != cellb.num ):                
                    icella, jcella = cella.num % 10, cella.num // 10
                    icellb, jcellb = cellb.num % 10, cellb.num // 10
                    contenta = self.grid.spr[icella][jcella].content 
                    contentb = self.grid.spr[icellb][jcellb].content                     
                    cellb.alpha = 0
                    cella.alpha = 0                     
                    if (contenta != contentb):
                        setTimeout(resetcell([cella, cellb]), 1000)
                        
    def play(self):
        self.get_curcell()
        if (self.mouse.tapped):
            self.inc_counter()
            self.comparator[self.counter] = self.curcell
            self.mouse.tapped = False
            self.check_comparator()


    def start(self):
        self.game.start()

memory = Memory()
memory.start()
```
