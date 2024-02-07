Flatbread is where I apply what I learned from Bagel engine to make 2d game engine using as little dependencies as possible. Same as Bagel, Flatbread uses ECS design but uses custom ecs registry without relying on entt dependency.

Today, I implemented a serialization and deserialization which is very simple with the ECS structure. 

All components inherit this:
```
struct SerializableComponent {
	virtual void Serialize(std::ofstream& fs) { throw("Serialize NOT IMPLEMENTED"); }
	virtual void Deserialize(std::ifstream& fs) { throw("Deserialize NOT IMPLEMENTED"); }
};
```
(as of today, there is only 1 component in the system therefore there is no system to filter out non-serializable components. I am not sure if there will be any component that shouldnt be serializable)

Following is the ``ECS::Coordinator::Serialize()``
```
for (auto it = componentManager->getComponentTypeIteratorBegin(); it != componentManager->getComponentTypeIteratorEnd(); it++) {
    auto compArray = componentManager->GetComponentArraySerializable(it->first);
    uint32_t stride = compArray->compSize/sizeof(SerializableComponent);
    uint32_t structNameLen = strlen(it->first);
    uint32_t compCount = compArray->size;
    fs.write(reinterpret_cast<const char*>(&structNameLen), sizeof(uint32_t));
    fs.write(reinterpret_cast<const char*>(it->first), sizeof(char) * (structNameLen+1));
    fs.write(reinterpret_cast<const char*>(&compCount), sizeof(uint32_t));
    
    //Remember that intel-based system uses little-endian
    for (uint32_t i = 0; i < compArray->size;i++) {
        compArray->componentArray[i * stride].Serialize(fs);
    }
}
```
It loops through all component types registered in the ``componentManager`` and receives the ``ComponentArray<SerializableComponent>`` version of the componentArray which is possible with the components inheriting ``SerializableComponent`` Then the stride is calculated because after casting componentArray, the actual components will be placed in indices ``i * stride`` where stride is calculated by dividing the size of a single component with the size of ``SerializableComponent`` 

For example, TranformComponent is at indices 0, 8, 16 because it is 56 bytes, which is equal to 7 SerializableComponent size.

When each component type is saved I write the length of the component name string, name of the component, and lastly the number of components in the component array. This is because ECS keeps track of the component by keeping a map of name of the component and the type of component. So thanks to the ECS structure, I can simply access all data of the same type rapidly.

Now that serialization is in place, I can start to explore the possibilities of network communication and state replication.