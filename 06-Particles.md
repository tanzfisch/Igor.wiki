# Introduction
The particles example shows how to set up particle systems and their corresponding emitters.

# Build
The code for this example can be found in the folder examples/06 Particles. In a vs[ver] sub folder you will find a visual studio solution which contains example project but also all dependent projects. So you just open this one and than build and start. If everything went right you gonna see the following screen. If not please don't hesitate to contact [tanzfisch](https://github.com/tanzfisch).

![2D Example](https://github.com/tanzfisch/Igor/blob/gh-pages/screenshots/Particles.png)

#Interaction
* Press left mouse button and drag to rotate the camera position around center of interest.
* Press **Space** to pause the particle systems

#Code
Well Particles is something you really don't want to configure in code. There fore in future version we can configure it using the ModelViewer and load it like model data later in the the scene. Until that here just one from the numerous particle systems within the example code.

First we define the color gradient of the particles during their life time. Independent from their real lifetime this gradient goes from 0.0 to 1.0. 0.0 defines birth of a particle and 1.0 the dead. So in this case we fade in from white transparent to white opaque and than fade out to black transparent. We don't need any other colors here because the color is already inside the texture.

    iGradientColor4f colors;
    colors.insertValue(0.0, iaColor4f(1.0, 1.0, 1.0, 0.0));
    colors.insertValue(0.2, iaColor4f(1.0, 1.0, 1.0, 1.0));
    colors.insertValue(0.4, iaColor4f(1.0, 1.0, 1.0, 1.0));
    colors.insertValue(1.0, iaColor4f(0.0, 0.0, 0.0, 0.0));

Now we define the life time of particles. Since this gradient has only one entry it means all particles emitted at any time will have a life time between 0.2 and 0.5 seconds.

    iGradientVector2f visibility;
    visibility.insertValue(0.0, iaVector2f(0.2, 0.5));

Next gradient defines that at any time the emission rate will be 4 particles per frame (this might change to something like particles per second in later versions).

    iGradientui emission;
    emission.insertValue(0.0, 4);

Now we define the starting velocity of the particles

    iGradientVector2f velocity;
    velocity.insertValue(0.0, iaVector2f(0.4, 0.7));

    iGradientVector2f startSize;
    startSize.insertValue(0.0, iaVector2f(3.0, 4.0));

    iNodeParticleSystem* particleSystem = static_cast<iNodeParticleSystem*>(iNodeFactory::getInstance().createNode(iNodeType::iNodeParticleSystem));
    _particleSystemIDs.push_back(particleSystem->getID());
    particleSystem->setMaterial(_particlesMaterial);
    particleSystem->setTextureA("particleFire.png");
    particleSystem->setFirstTextureTiling(4, 4);
    particleSystem->setColorGradient(colors);
    particleSystem->setEmissionGradient(emission);
    particleSystem->setStartVisibleTimeGradient(visibility);
    particleSystem->setStartSizeGradient(startSize);
    particleSystem->setStartVelocityGradient(velocity);
    particleSystem->setPeriodTime(2.0);
    particleSystem->setVortexTorque(0.2, 0.5);
    particleSystem->setVorticityConfinement(0.05);
    particleSystem->setVortexRange(10.0, 15.0);
    particleSystem->setVortexApperanceIntervall(5);
    _scene->getRoot()->insertNode(particleSystem);
    particleSystem->start();

    iNodeEmitter* emitter = static_cast<iNodeEmitter*>(iNodeFactory::getInstance().createNode(iNodeType::iNodeEmitter));
    particleSystem->setEmitter(emitter->getID());
    emitter->setType(iEmitterType::Disc);
    emitter->setSize(3);

    iNodeTransform* transform = static_cast<iNodeTransform*>(iNodeFactory::getInstance().createNode(iNodeType::iNodeTransform));
    transform->translate(-2, -4, 40);
    transform->insertNode(emitter);
    _scene->getRoot()->insertNode(transform);

