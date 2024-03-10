
csci 522, SoSunPark Assignment 4
video links: https://drive.google.com/drive/folders/1SQKBqizoCGP8EoSsQCSWsWkD_TxJlX0k?usp=sharing
OR https://tinyurl.com/sosun-cs522-assign4

### Implement Physics Collision of moving soldier and static car
- add Physics Component to both Soldier and Static Mesh
- Save Sphere Bounding Volume to Soldier Mesh
- Save min, max, AABB vertex position data to Static Mesh data
- Calculate its collision in runtime / update functions

### GameContext
- PhysicsComponent - Box collider or Sphere collider

- PhysicsManager: save PhysicsComponents in array

- public variable g_physicsManager saving physics components

### SceneNode.h
- add physics component: `PE::PhysicsComponent m_physicsComponent;`

### GameObjectManager
`void GameObjectManager::do_CREATE_MESH`

- initalize physicsComponent for static mesh; box collider
- save static Mesh's values such as min, max vertices, isBox, isPhysics, reference to the object inside the physics component. 

```cpp
Handle parentMesh = pMeshInstance->getFirstParentByType<Mesh>();
Matrix4x4 worldPosMatrix = pSN->m_base;
// box model space
Vector3 b_minVertex = parentMesh.getObject<Mesh>()->m_min_vertex;
Vector3 b_maxVertex = parentMesh.getObject<Mesh>()->m_max_vertex;
```

- I have saved Mesh's min, max vertex information through `MeshCPU.cpp`, `PositionBufferCPU.cpp`, `Mesh.h`
- Using these information, I calculated bounding volume AABB in `MeshManager.cpp`
  - saving the data in `pMesh->m_boundingVolumeVertices[]`

- save physics component to physicsManager array

### Soldier: SoldierNPCBehaviorSM

- Add physics component
```cpp
void SoldierNPCBehaviorSM::do_UPDATE(PE::Events::Event *pEvt)
{
  // soldier pointer
	SoldierNPC* pSol = getFirstParentByTypePtr<SoldierNPC>();
	PE::Handle hSoldierSceneNode = pSol->getFirstComponentHandle<PE::Components::SceneNode>();
  // world position
	Matrix4x4 base = hSoldierSceneNode.getObject<PE::Components::SceneNode>()->m_worldTransform;

	// Assign4 bounding volume for moving soldier
	// DebugRenderer does not work here.
	PE::PhysicsComponent s_pc = hSoldierSceneNode.getObject<PE::Components::SceneNode>()->m_physicsComponent;
	s_pc.pc_handlePtr = &hSoldierSceneNode;   // real-time scenenode & pos of the soldier, it might try to run 2nd soldier which is not in the scene.
	s_pc.s_pos = base.getPos() + Vector3(0, 1.0, 0);  // adding 1 y up because SN-pos is on the ground bottom.
}
```

- Draw the bounding sphere for Soldier for debug rendering
  - `void SoldierNPCBehaviorSM::do_PRE_RENDER_needsRC(PE::Events::Event *pEvt)`
  - Use `DebugRenderer::Instance()->createLineMesh` to connect points as line

### ClientGameObjectManagerAddon
`void ClientGameObjectManagerAddon::createSoldierNPC`

- initalize physicsComponent for soldier; sphere collider

- save sphere collider's field values such as radius, isPhysics, isSphere, reference to the object

- save physics component to physicsManager array
(update pos or scenenode info in SoldierBehaviorNPC)

### Execute Physics Collision Calculation in SoldierNPCMovementSM or GameThreadJob's EVENT_PHYSICS_START

- loop through g_physicsManager > physicsComponent

- add gravity to soldier position as a default.

- calculate box (min max) and sphere distance

```cpp
float distance = sqrtf(
	(x - center_sphere.m_x) * (x - center_sphere.m_x) +
	(y - center_sphere.m_y) * (y - center_sphere.m_y) +
	(z - center_sphere.m_z) * (z - center_sphere.m_z)
);
```

- `if distance < sphereCollider_radius`
	- it's either colliding with ground and/or Static Mesh
	- if it's colliding y direction, resolve/offset the gravity (to not fall down) 
	- else, use the formula of resetting the direction/path of soldier
  ```cpp
		// formula: velocity + (collisionNorm + distance) 
		Vector3 vel = desiredPos - curPos;
		Vector3 coll = center_sphere - Vector3(x, y, z);
		coll.normalize();
		Vector3 f_pos = vel * 0.1 + (coll * distance);
		f_pos.normalize();
		f_pos = f_pos * 0.03;
		sphereSN->m_base.setPos(curPos + f_pos);
  ```
### SoldierBehaviorNPC
`void SoldierNPCBehaviorSM::do_PRE_RENDER_needsRC(PE::Events::Event *pEvt)`

- get soldierNPC with PhysicsComponent attached, and draw the temporary lines for sphere collider to check.

- *RC: rendering context*

### Draw debugging lines SH_DRAW.cpp

- `void SingleHandler_DRAW::do_GATHER_DRAWCALLS(Events::Event *pEvt)`
  - change if(false ~) to if(true) for frustum culling or bounding volume debugging lines

### Collision testing code

```cpp

// add gravity by default
Vector3 gravity = Vector3(0, -1, 0);
pSN->m_base.setPos(curPos + gravity);

bool isColliding = distance < 1; // less than
Vector3 up = Vector3(0, 1, 0);
Vector3 intersect = Vector3(x, y, z) - center_sphere;
Vector3 norm = up.crossProduct(intersect) * 0.01;
// collision direction is normalized vector of intersect
intersect.normalize();
Vector3 collisionDir = intersect;

// wouldn't show when there is only ground collision (d = 1), y direction
if (isColliding) {
  
  // test: if colliding, move to right
  // Vector3 right = Vector3(0.1, 0, 0);
  // pSN->m_base.setPos(curPos + right);
  // PEINFO("collision distance %f", distance);

  // change soldier position
  pSN->m_base.setPos(norm + curPos);
  PEINFO("colliding direction: %f %f %f", collisionDir.m_x, collisionDir.m_y, collisionDir.m_z);

  if (collisionDir.m_y == 0) {
    PEINFO("no bottom ground. need to fall");
    Vector3 gravity = Vector3(0, -3.0, 0);
    pSN->m_base.setPos(curPos + gravity);
  }
}
if (collisionDir == Vector3(0, 0, 0)) {
  PEINFO("yes bottom ground: % f % f % f", collisionDir.m_x, collisionDir.m_y, collisionDir.m_z);
  // keep moving. only the ground plane is collision.
  // pSN->m_base.setPos(norm + curPos);
}
// gravity raycast check.
// if colliding
// check collision direction: intersect
// normalize vector magnitude unit vector
// if unit vector is straight down == Vec(0, -1, 0) means sth is at bottom
// cancel gravity OR (add gravity right before collision detection)
// else 
// move to the right.  

bool isColliding = (distance) < 2.0; // less than

Vector3 collisionDir = (closest - center_sphere);
collisionDir.normalize();
PEINFO("colliding direction: %f %f %f", collisionDir.m_x, collisionDir.m_y, collisionDir.m_z);
Vector3 gravity = Vector3(0.0f, -0.001f, 0.0f);
// pSN->m_base.setPos(curPos + gravity);

if (collisionDir == Vector3(0.0, -2.0, 0.0)) {
    PEINFO("ground exists");
    Vector3 cancelGravity = Vector3(0.0f, 0.001f, 0.0f);
    // pSN->m_base.setPos(curPos + cancelGravity);
}
if (isColliding) {
    
    // if colliding, move to right
    Vector3 right = Vector3(0.1, 0, 0);
    pSN->m_base.setPos(curPos + right);
    PEINFO("collision distance %f", distance);

    // change soldier position
    // Vector3 up = Vector3(0, 1, 0);
    // Vector3 intersect = Vector3(x, y, z) - center_sphere;
    // Vector3 norm = up.crossProduct(intersect) * 0.1; // multiply magnitude
    // pSN->m_base.setPos(norm + curPos);
}


    if (collisionDir.m_x == 0 && collisionDir.m_y == 0 && collisionDir.m_z != 0) {
        PEINFO("colliding in z direction only");
    }
    if (collisionDir.m_x != 0 && collisionDir.m_y == 0 && collisionDir.m_z != 0) {
        PEINFO("no ground??");
        Vector3 gravity = Vector3(0, -0.01, 0);
        pSN->m_base.setPos(curPos + gravity);
    }

    // hitting ground conditions.
    // 1. before norm: 0 1 0
    // 2. after norm: 0 1 0 
    // 3. distance = 1
    
    bool hittingGround = collisionDir == Vector3(0, 1.0, 0);

    if (hittingGround) {
        PEINFO("hitting ground???");
    }

```