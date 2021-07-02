If you need a quick and easy blur filter for your GameMaker Studio 2 project, use this one!
It's quite fast and the intensity (radius) is fully adjustable.

![Blur](https://i.imgur.com/CYHmYs6.png)

# [Download](https://github.com/XorDev/1PassBlur/archive/main.zip)

**Here's how it works:**
It samples the texture in a golden-angle spiral, evenly spacing out all samples at any radius. It also uses a hash function to randomize the spiral orientation, making the pattern unnoticeable at lower radii. If you're looking for using a large radius, highly efficient blurring, check out my [Dual-Kawase blur](https://github.com/XorDev/Dual-Kawase/wiki). But this is an easy and effective solution that should be adequate for most cases.