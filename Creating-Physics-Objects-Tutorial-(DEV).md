## This is a tutorial on how the developers of this game can create a physics object that can be picked up by the player:

1. Place an object in the scene that you wish to be able to be picked up and thrown.

2. Add a rigidbody to the object, and give the object a mass value

3. Add the ThrowObjectG script to the object, and set the throwforce to something in the low hundreds. Every other public variable can be ignored for now as they are WIP.

4. If the object has any child objects, add mesh colliders to each of the child objects. This allows the raycast to get the collider when picking up the object. If the object does NOT have any child objects already, right-click the object in the scene hierarchy, and click create empty game object. This will create an empty game object as a child of the object in-question. Add a mesh collider to this, and don't forget to set the mesh to whatever object mesh you're creating the physics object of.

5. Make sure the parent game object is selected and then change the tag from "untagged" to "PhysicsObject" to allow the raycast to find objects that are able to be picked up.

6. Now, dragging the object into the project's prefabs folder will allow a prefab to be created, and therefore eliminate the need for this process for duplicates of this item across the same or multiple scenes.