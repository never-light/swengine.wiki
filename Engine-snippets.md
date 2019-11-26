## ECS module overview

### Game object creation

```cpp
GameObject* obj = gameWorld->createGameObject();

ComponentHandle<Transform> transformHandle = obj->addComponent<TransformComponent>();
transformHandle->getTransform()->move(0.0f, 0.3f, 0.0f);

ComponentHandle<MeshRendererComponent> meshHandle = obj->addComponent<MeshRendererComponent>();
meshHandle->setMeshInstance(meshGeometryInstance);

// Own material for each submesh
meshHandle->setMaterialsInstances({ materialInstance1, materialInstance2 });
```

### Game system creation

```cpp
class MeshRenderingSystem : public GameSystem {
public:
    MeshRenderingSystem() { ... }

    ~MeshRenderingSystem() override { ... };

    void configure(GameWorld *gameWorld) override { ... };
    void unconfigure(GameWorld *gameWorld) override { ... };

    void update(GameWorld *gameWorld, float delta) override {

    };
    
    void render(GameWorld *gameWorld) override {
        for (const GameObject* obj : gameWorld->allWith<MeshRendererComponent, TransformComponent>()) {
            const auto& meshComponent = obj->getComponent<MeshRendererComponent>();
            // ...
        }        
    }
};
```

## Resource management module overview

### Resource type declaration
```cpp
resourceManager->declareResourceType<ShaderResource>();
resourceManager->declareResourceType<MeshResource>();
```

### Resource declaration
```cpp
resourceMgr->declareResource<ShaderResource>("simple_vertex_shader", ResourceSource{
    ResourceSourceFile{ "../resources/shaders/test.glsl" },
    ShaderResourceParameters(GL_VERTEX_SHADER)
});
```

```cpp
resourceMgr->declareResource<MeshResource>("simple_mesh", ResourceSource{
    ResourceSourceFile{ "test.mesh" },
    MeshResourceSourceParameters()
});
```

### Resource instancing

```cpp
// Resource instance does not load mesh at the moment of instantiation
shared_ptr<ResourceInstance> instance = resourceMgr->getResourceInstance("simple_vertex_shader");

// Resource will be loaded after getResource operation
ShaderResource resource = instance->getResource<ShaderResource>();
```

## Graphics module overview

### Manual mesh creation

```cpp
triangleGeometry = std::make_shared<Mesh>();

triangleGeometry->setVertices({
    glm::vec3(0.0f, 0.5f, 1.0f),
    glm::vec3(-0.5f, -0.5f, 1.0f),
    glm::vec3(0.5f, -0.5f, 1.0f),

    glm::vec3(0.0f, 0.0f, 1.0f),
    glm::vec3(-0.2f, -0.2f, 1.0f),
    glm::vec3(0.1f, -0.3f, 1.0f),
 });

 triangleGeometry->setNormals({ {}, {}, {}, {}, {}, {} });
 triangleGeometry->setUV({ {}, {}, {}, {}, {}, {} });

 triangleGeometry->addSubMesh({ 0, 1, 2, 3, 4, 5 });
 triangleGeometry->addSubMesh({ 1, 2, 3 });
```