### Common information

```cpp
// Firstly, we need to get GraphicsResourceFactory object
GraphicsResourceFactory* graphicsResourceFactory = ...;
```

### Texture creation example 

```cpp
Texture* colorTexture = resourceFactory->createTexture();

colorTexture->setTarget(Texture::Target::_2D);
colorTexture->setInternalFormat(Texture::InternalFormat::RGBA8);
colorTexture->setSize(1024, 1024);
colorTexture->create();

colorTexture->bind();
colorTexture->setData(Texture::PixelFormat::RGBA, Texture::PixelDataType::UnsignedByte, nullptr);
```

### Render target creation example

We will use the colorTexture object from previous example.

```cpp
RenderTarget* renderTarget = resourceFactory->createRenderTarget();
renderTarget->create();

renderTarget->bind();
renderTarget->attachComponent(RenderTarget::Component::Color, colorTexture);
renderTarget->setClearColor(1.0f, 0.0f, 0.0f);
renderTarget->unbind();
```