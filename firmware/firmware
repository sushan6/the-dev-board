import time
import board
import adafruit_apa102

DAT = board.GP15
CLK = board.GP14

NUM_PIXELS = 8

pixels = adafruit_apa102.APA102(
    CLK, DAT, NUM_PIXELS, brightness=0.1, auto_write=True
)

while True:
    for i in range(NUM_PIXELS):
        pixels[i] = (255, 0, 0)
        time.sleep(0.05)
        pixels[i] = (0, 0, 0)

    for i in range(NUM_PIXELS - 1, -1, -1):
        pixels[i] = (0, 0, 255)
        time.sleep(0.05)
        pixels[i] = (0, 0, 0)
