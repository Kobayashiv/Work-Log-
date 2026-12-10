# Work-Log-
A work Log dedicated to  my prototype game for my 3rd year project 

## Tuseday 24th ##
I've begun working on a New unity project that's made to showcase the concept for my third year project I started by trying to implement the movement into the project but following a guide on YouTube but I had a problem with the code I put in. it was that while I was following the tutorial and setting up the jump and movement script the required component that's used to make physics work in the engine properly wasn't functioning properly and I was very lost to why that was { RequireComponent(typeof(Rigidbody2D))]. In the end I ended up leaving the script alone to figure out another day once I got more assistance with coding from David. The main objective I wanted to do was implement a swinging system that reacts to being near an object that the wire can attach to and move side ways which it will create momentum from while it was swinging from a attachable object but I ended up not achieving it due to fatigue. 
Time Spent 2 Hours 

## Thursday 26th ##
At 2am I met up with David  to discuss what I wanted to work on for my final year project I discussed the swinging mechanic that I wanted to make for one of my components  I showed him an example of a 3D Game called Chaindive https://youtu.be/n7FWlmoY5IM?si=XJ8uvYYJLSXvzWLZ as reference of what I want to recreate for the project and he stated that it's really complicated to recreate something like that in unity due to the amount of code that'll have to be written for it to function properly. I then showed him another reference of a game that also used swinging physics called Umihara Kawase https://youtu.be/f7fTyhNsXB8?si=Z9OvEWse_cGdW0RM and was a much better reference since there's less code to write for it to work. After wards he helped me fix the code for the required component so that the physics can automatically work on the Game Object that's the PlayerCharacter. 
the problem that I was facing that I had the wrong closing brackets for the code to function properly it was { instead of the [ that was the correct line of code to activate it. Afterwards we spend time adding the jump fuction and move input to work 

private void Jump()
{
    rb.linearVelocityY = JumpForce;
} 

for the move input the void that was written out was 

private void readinput ()
{
    Keyboard kb = Keyboard.current;

    if (kb.aKey.isPressed) moveInput = -1f; 
    if (kb.dKey.isPressed) moveInput = 1f;

    if (kb.spaceKey.wasPressedThisFrame) Jump();
    if (kb.upArrowKey.wasPressedThisFrame) ThrowLine();
}
Then we begun to add a private void where it'll include 3 different pieces of code to the project so that upon starting the project when I press up on the arrow key it'll be able to attach to 3 nearby squares blocks that all have a swinging point. David turned the square blocks and the swinging point into prefabs so that we can reuse the same assets again. The swinging point is the green dot where the player will be swinging from in the game.
David originally added a recast because I he thought that the player was going to use the blocks to swing from them so he added it in but cancelled it out with // because it wasn't what I was aiming for with the project. 

private void ThrowLine()
{
    //RaycastHit2D hit = Physics2D.Raycast(linePoint.position, Vector2.up,10f,swingLayer);
    //if (hit) { Debug.Log("Swinging"); }
   closestSwing =  ClosestSwing();
    RotateTowardsSwing(closestSwing);
    StretchLine(closestSwing);
    Debug.Log(closestSwing.name);
}

Next came a line of code to get the line to rotate when it detects a different swing point 

private void RotateTowardsSwing(Transform swing)
{
    linePoint.eulerAngles = Vector3.zero;
    Vector3 look = transform.InverseTransformPoint(swing.GetChild(0).position);
    float angle = Mathf.Atan2(look.y, look.x) * Mathf.Rad2Deg - 90;
    linePoint.Rotate(0,0,angle);
}

Line of code for the line to stretch when in a different position in game

private void StretchLine(Transform swing)
{
    float dis = Vector2.Distance(swing.GetChild(0).position, linePoint.position);
    linePoint.localScale = new Vector3(1f, dis * 3f, 1f);
}

finally a line of code that implements the function to detect the swinging point from the nearest block 

 private Transform ClosestSwing()
 {
     float closest = Mathf.Infinity;
     Transform closestSwing = null;
     foreach (Transform t in swings)
     {
         float dis = Vector2.Distance(t.GetChild(0).position, transform.position);
         if (dis < closest)
         {
             closest = dis;
             closestSwing = t;
         }
     }
     
     return closestSwing;
 }
 At the end of our meet up David gave me a link to a video that shows someone made grappling hook in 2D Unity so he can see what I thought about it before we went ahead and implement it into the project Next time we meet again. 
Time Taken 3 Hours 

## December 4th ##
I followed the video that David has given me and I failed to make the grappling system in the video work but I've successfully wrote the code down correctly the reason why I think its not working is because its overlapping with the swinging code that we did last week. I will get David's assistance on this next week to figure out the issue why its not working 
Time taken 1 hour 

December 8th 
I asked Paul to help me figure out the issue with what was wrong with the code and the problem wasn't the code it was that unity was using a new input system and that to make it work in unity it needs to be set to the legacy version and it worked out of the box afterwards. it still needed a lot of work and had a few problems like the square twitching which its swinging from the boxes but it was a success regardless 
Time taken 3 mins 
