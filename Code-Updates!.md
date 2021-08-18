# Wed 18 Aug, Lesson 3

**Bug Fixes and Changes**
* The problem of the ball not rolling in Level 2 has been fixed, turns out there was some error with the physics and the GameComponent. Replacing the ball from Level 2 to Level 1 fixes it. 
* Added new obstacles and a 'track' to Level 2
* Fixed the checkpoint in Level 1, so that every time the ball passes through it updates the myXYZ variables, so that it will automatically save.
* For Level 2, I have increased the wind so that the grass and trees look more realistic
Added sound effects and background nature sounds

*Changing the rolling ball mechanic so that it would move in the direction of the camera? So that if the Up key was pressed for example it would not go in the direction of ‘Z’, but rather ‘Forward’ according to the direction that the camera is looking at.*
``using System.Collections;
using System.Collections.Generic;
using UnityEditor;
using UnityEngine;

public class RollingBall : MonoBehaviour
{

    public float ballSpeed;
    public float myX = 0;
    public float myY = 0;
    public float myZ = 0;

    private float loadedX, loadedY, loadedZ = 0;

    //Declaring Jump variable
    public int nbJumps = 0;


    // Update is called once per frame
    void Update()
    {
        //

        float xSpeed = Input.GetAxis("Horizontal");
        float ySpeed = Input.GetAxis("Vertical");
        Rigidbody body = GetComponent<Rigidbody>();
        GetComponent<Rigidbody>().maxAngularVelocity = 10f;
        myX = body.transform.position.x;
        myY = body.transform.position.y;
        myZ = body.transform.position.z;


        Vector3 dir = Camera.main.transform.forward;
        Vector3 hor = Camera.main.transform.right;
        Vector3 fixed_dir = Camera.main.transform.rotation * dir;
        

        //transform.localEulerAngles = new Vector3(transform.localEulerAngles.x, Camera.main.transform.localEulerAngles.y, transform.localEulerAngles.z); 
        //body.AddForce(new Vector3(xSpeed, 0, ySpeed)* ballSpeed * Time.deltaTime);
        //body.AddTorque(new Vector3(ySpeed, 0, -xSpeed) * ballSpeed * Time.deltaTime);

        //body.AddForce((fixed_dir*ySpeed)* ballSpeed * Time.deltaTime);

        body.AddForce((fixed_dir*ySpeed + hor*xSpeed)* ballSpeed * Time.deltaTime);


        if (Input.GetKeyDown(KeyCode.Space) && nbJumps < 2)
        {
            body.AddForce(new Vector3(0, 12500f, 0));
            //jump here
            nbJumps = nbJumps + 1;
            Debug.Log("Jump Initiated!");
            
            
        }

        if(GetComponent<Collider>().gameObject.tag == "Untagged")
        {
            Debug.Log("tags");
            nbJumps = 0;
        }

        if (Input.GetKeyDown(KeyCode.S))
        {

            PlayerPrefs.SetFloat("SavedX", myX);
            PlayerPrefs.SetFloat("SavedY", myY);
            PlayerPrefs.SetFloat("SavedZ", myZ);
            Debug.Log("Saving file: X= " + myX + ", Y= " + myY + ", Z= " + myZ);
        }

        if (Input.GetKeyDown(KeyCode.R))
        {
            nbJumps = 0;
        }


        if (Input.GetKeyDown(KeyCode.L))
        {
            Debug.Log("L Pressed");
            if (PlayerPrefs.HasKey("SavedX"))
            {
                loadedX = PlayerPrefs.GetFloat("SavedX");
                loadedY = PlayerPrefs.GetFloat("SavedY");
                loadedZ = PlayerPrefs.GetFloat("SavedZ");
                Debug.Log("Loaded file: X= " + loadedX + ", Y= " + loadedY + ", Z= " + loadedZ);
                Vector3 loadedVector = new Vector3(loadedX, loadedY, loadedZ);
                //transform.Translate(loadedX, loadedY, loadedZ, Space.World);
                transform.position = loadedVector;

            }

                
        }




    }
    //Function to load the game
    void LoadGame()
    {
        float loadedX = 0.0f;
        if (PlayerPrefs.HasKey("SavedFloat"))
        {
            loadedX = PlayerPrefs.GetFloat("SavedFloat");
            Debug.Log("Loaded X -- " + loadedX);
        }

    }

    public void OnCollisionEnter(){
        {
            Debug.Log("collision - Wall");
            nbJumps = 0;
        }

    }

}``