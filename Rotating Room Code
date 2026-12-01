import math
from PIL import Image
im = Image.new('RGB', (500, 500))
frames = []

centerpoint = (250, 250)
vectors = []
def line(p1, p2, im):
    x1, y1 = p1
    x2, y2 = p2
    if x2 == x1:
        return
    m = (y2-y1)/(x2-x1)
    if abs(m) <= 1:
        b = y1-m*x1
        if (x1 > 1000 and x2 > 1000) or (x1 < 0 and x2 < 0):
            return
        if x1 > 1000:
            x1 = 999
            y1 = math.floor((x1*m)+b)
        elif x1 < 0:
            x1 = 0
            y1 = math.floor((x1*m)+b)
        if x2 > 1000:
            x2 = 999
            y2 = math.floor((x2*m)+b)
        elif x2 < 0:
            x2 = 0
            y2 = math.floor((x2*m)+b)
        for i in range(x2,x1,(x1-x2)//abs(x1-x2)):
            if y2 > 999 or y1 > 999:
                return
            im.putpixel((i, math.floor((i*m)+b)), (255, 255, 255))
            
    else:
        b = x1-(1/m)*y1
        if (y1 > 1000 and y2 > 1000) or (y1 < 0 and y2 < 0):
            return
        if y1 > 1000:
            y1 = 999
            x1 = math.floor((y1*m)+b)
        elif y1 < 0:
            y1 = 0
            x1 = math.floor((y1*m)+b)
        if y2 > 1000:
            y2 = 999
            x2 = math.floor((y2*m)+b)
        elif y2 < 0:
            y2 = 0
            x2 = math.floor((y2*m)+b)
        if x1 > 1000 or x1 < 0 or x2 > 1000 or x2 < 0:
            return
        for i in range(y2,y1,(y1-y2)//abs(y1-y2)):
            im.putpixel((math.floor((i*(1/m))+b), i), (255, 255, 255))
            
for g in range(90):
    vectors = []
    vector1 = []
    frames.append(Image.new('RGB', (1000, 1000)))
    for b in range(4):
        x = math.floor(math.cos(math.radians(g + b*90)) * 1000 + 500)
        scale = math.floor(math.sin(math.radians(g + b*90)) * 300 + 900)

        x += math.floor(math.sin(math.radians(g + b*90)) * 500 * math.cos(math.radians(g + b*90)))
        if math.sin(math.radians(g + b*90)) < 0:
            if x > 0 and x<1000:
                for u in range(scale):
                    frames[g].putpixel((x,int(500 + scale//2)-u), (255, 255, 255))
        vectors.append((x, int(500 + scale//2)))
        vector1.append((x, int(500 -scale//2)))
    for m in range(1,3):
        if (vectors[m][1] < 1000) or (vectors[m+1][1] < 1000 and vectors[m+1][0] > 0 and vectors[m+1][0] < 1000):
            line(vectors[m], vectors[m+1], frames[g])
            line(vector1[m], vector1[m+1], frames[g])
    if (vectors[0][1] < 1000) or (vectors[3][1] < 1000 and vectors[3][0] > 0 and vectors[3][0] < 1000):
        line(vectors[3], vectors[0], frames[g])
        line(vector1[3], vector1[0], frames[g])
# line((300, 285), (250, 295), im)
# im.show()
frames[0].save('rotating_room.gif', format='GIF', append_images=frames[1:], save_all=True, duration=5, loop=0)
