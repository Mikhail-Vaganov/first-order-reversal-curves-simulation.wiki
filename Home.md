# Welcome to the First order reversal curves simulations wiki!

The project is developed as a tool which I use to test magnetization models during preparation of my PhD thesis.

Shortly speaking, the FORC experiment can provide one with a greater amount of information upon magnetization of a sample in relation to an external magnetic field. The FORC diagrams, produced in accordance with the standard algorithm [1] represent distribution of magnetic particles inside the sample over the magnetization switching fields and the fields representing shifts of hysteresis loops relative to the origin.

## Models of magnetic particles
### Hysteron
A particle possessing a rectangular hysteresis loop is called *hysteron*. Magnetization of such particles can be simulated by instances of the Hysteron class:
```python
h = Hysteron(2.0, -2.0)
h.draw(directory_for_saving_the_plot)
``` 
![Hysteron image:)](https://github.com/Mikhail-Vaganov/first-order-reversal-curves-simulation/blob/master/Miscellaneous/img/hysteron_2_2.png)

### Stoner-Wohlfarth model
Single domain ferromagnetic particles can be well described by the Stoner-Wohlfarth model, where the magnetic moment of the particles tends to be directed along the easy-axis and also along the external magnetic moment. Such particles can be simulated by instances of the SwParticle class: 
```python
sw = SwParticle(numpy.pi/6)
sw.draw(directory_for_saving_the_plot)
``` 
![Here might be representation plot of the SW particle](https://github.com/Mikhail-Vaganov/first-order-reversal-curves-simulation/blob/master/Miscellaneous/img/sw_particle_pi_6.png)

## Magnetic matters
Samples being subjected to the FORC experiment are modelled by the SingleParticleMatter and ManyParticlesMatter classes. It is clear, that the former represents objects containing identical magnetic particles, the latter can simulate a sample containing different particle-instances of classes inherited from the MagneticParticle class.

Here is an example of a sample containing the Stoner-Wohlfarth particles evenly distributed over the angle between anisotropy axis and the direction of the external magnetic field:
```python
particles_number = 1000
psi = np.linspace(0,numpy.pi, particles_number)
particles_number = 1001
psi = np.linspace(0,np.pi, particles_number)

particles = np.array([SwParticle(psi[i]) for i in range(particles_number)])
matter = ManyParticlesMatter(particles)
matter.draw_matter_representation(output_directory)
``` 
![1000 SW particles magnetisation](https://github.com/Mikhail-Vaganov/first-order-reversal-curves-simulation/blob/master/Miscellaneous/img/1000_sw_particle_matter.png)

## FORC diagrams
The PikeFORC class offers methods for simulating the FORC experiments along with calculating and plotting the FORC diagrams:
```python
forc = PikeFORC(1.25, -0.5, 0.5, matter, output_directory)
forc.magnetization_forc()
forc.calculate_forc_distribution()
forc.draw_forc_diagram_hc_hu()
``` 
![1000 SW particles magnetisation](https://github.com/Mikhail-Vaganov/first-order-reversal-curves-simulation/blob/master/Miscellaneous/img/1000_sw_particle_forc.png)

The plotted FORC diagram is not very interesting, because our particles do not interact with each other and their switching fields vary between 1 and 0.5.
# References
1. C.R. Pike, A.R. Roberts, K.L. Verosub, JAP 85 (1999), 6660-6666