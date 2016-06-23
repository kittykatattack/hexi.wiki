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

You can play and match two colors...

```python
color1 = rgb2hex("rgba(255,0,0,0)")
color2 = rgb2hex("rgba(255,255,0,0)")
color3 = rgb2hex("rgba(255,255,255,0)")
color4 = rgb2hex("rgba(255,0,255,0)")
color5 = rgb2hex("rgba(255,80,80,0)")
color6 = rgb2hex("rgba(255,128,0,0)")
color7 = rgb2hex("rgba(255,128,255,0)")
color8 = rgb2hex("rgba(255,0,128,0)")

colors = [color1,color2, color3, color4, color5, color6, color7, color8]
allcolors = [color for  tuplecolor in zip(colors, colors) for color in tuplecolor]
shuffle(allcolors)

def choose(liste):
    index = Math.floor(Math.random() * len(liste));
    return liste[index]

# Main Grid wich contents all the cells
# Grille principale contenant les cellules
class Grid:
    def __init__(self, game, rows=4,  cols=4):
        self.offset = 4
        self.game = game
        self.rows = rows
        self.cols = rows
        self.ligs = [[0 for i in range(self.rows)] for j in range(self.cols)]
        self.spr = [[0 for i in range(self.rows)] for j in range(self.cols)]

    def _display(self):  
        num = 0
        for i in range(self.cols):
            for j in range(self.rows):
               posx, posy  = j *(128  + self.offset ), i * (128  + self.offset ) 
               #rect = self.game.sprite("images/explorer.png")
               rect = self.game.rectangle(128, 128, colors[num%2])
               rect.x =  posx #+ 16
               rect.y =  posy #+ 14
               rect.num = num
               rect.content = choose(choices)
              
               rectb = self.game.rectangle(128, 128, "blue")
               rectb.x = posx
               rectb.y = posy
               rectb.num = num
               
               rectb.alpha = 0

               self.ligs[i][j] = rectb
               self.spr[i][j] = rect


               num += 1


    def  display(self):
        numcells = self.rows * self.cols
        cells = range(16)
        shuffle(cells)
        shuffle(colors)
        for num in cells:
            color = allcolors[num]
            i, j = num % self.cols, num // self.rows
            posx, posy  = j *(128  + self.offset ), i * (128  + self.offset ) 
            rect = self.game.rectangle(128, 128, color)
            rect.x = posx
            rect.y = posy
            rect.num = num
            rect.content  = color
            rectb = self.game.rectangle(128, 128, "blue")
            rectb.x = posx
            rectb.y = posy
            rectb.num = num
            self.ligs[i][j] = rectb
            self.spr[i][j] = rect
               
           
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
        numrows = self.grid.rows
        numcols = self.grid.cols 
        liste = [1,2,3,4]

        def resetcell(cells):
            def _reset():
                cells[0].alpha = 1
                cells[1].alpha = 1
            return _reset 

        if len(self.comparator) > 1:
            cella, cellb = self.comparator[0], self.comparator[1]
            if (cella.num != cellb.num ):                
                    icella, jcella = cella.num % numcols, cella.num // numrows
                    icellb, jcellb = cellb.num % numcols, cellb.num // numrows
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
