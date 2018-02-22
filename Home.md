# object_translation branch

In this branch we will implement some additional loss modifications that I think it will help to have better
images.
1. Reconstruction loss for going for one domain to the other. This is kind of what is done in the content-GAN of the Apple paper. Here we will have 2 losses, one from the discriminator and the other from the pixel wise distance.
2. Reconstruction loss should be highly weighted for the objects. I think that if we weight more the pixel distance loss in the objects we want to detect it will benefit. We can do this when we start from the simulated images since we have the mask of the objects, but not when starting from real images.
3. Add high-frequency noise when we input a generated image. I think that this could help since the network is maybe embedding some kind of info in the image to do the reconstruction.
4. Instead of checking the reconstruction in the pixel space, use the latent space. Z(a1-->b1) should be close to Z(b1->a1), and to Z(a1-->a1'-->(a1'' or b1'))  
