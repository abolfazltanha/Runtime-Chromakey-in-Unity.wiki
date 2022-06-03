using System;

using System.Collections;

using System.Collections.Generic;

using UnityEngine.UI;

using UnityEngine;

using UnityEngine.XR.ARFoundation;

using UnityEngine.XR.ARSubsystems;

public class ARClicktoPlace : MonoBehaviour

{

    public GameObject Model;

    public GameObject objectToPlace;

    public GameObject placementIndicator;

    private ARSessionOrigin arOrigin;

    private ARRaycastManager arRaycast;

    private Pose placementPose;

    private bool placementPoseIsValid = false;

    private bool onetime = true;

    public Camera ARCam;

    public string ChromakeyMode;

    void Start()

    {

        arOrigin = FindObjectOfType<ARSessionOrigin>();

        arRaycast = FindObjectOfType<ARRaycastManager>();

        ChromakeyMode = PlayerPrefs.GetString("ChromakeyMode");

        if (ChromakeyMode == "True")

        {

            placementIndicator.SetActive(false);

            Model.SetActive(false);

        }

    }

    void Update()

    {

        if ( onetime && ChromakeyMode == "False")

		{

            UpdatePlacementPose();

            UpdatePlacementIndicator();

            if (placementPoseIsValid && Input.touchCount > 0 && Input.GetTouch(0).phase == TouchPhase.Began)

            {

                PlaceObject();

            }

        }

    }

    private void PlaceObject()

    {

        if (onetime == true)

        {

            GameObject obj = Instantiate(objectToPlace, placementPose.position, placementPose.rotation);

            Model.transform.localPosition = obj.transform.localPosition;

            Model.transform.localRotation = obj.transform.localRotation;

            onetime = false;

            placementIndicator.SetActive(false);

            GetComponent<ARClicktoPlace>().enabled = false;

        }

    }

    private void UpdatePlacementIndicator()

    {

        if( onetime )

		{

            if (placementPoseIsValid)

            {

                placementIndicator.SetActive(true);

                placementIndicator.transform.SetPositionAndRotation(placementPose.position, placementPose.rotation);

            }

            else

            {

                placementIndicator.SetActive(false);

            }

        }

    }

    private void UpdatePlacementPose()

    {        

        var screenCenter = ARCam.ViewportToScreenPoint(new Vector3(0.5f, 0.5f));

        var hits = new List<ARRaycastHit>();

        

        arRaycast.Raycast(screenCenter, hits, TrackableType.Planes);

        placementPoseIsValid = hits.Count > 0;

        if (placementPoseIsValid)

        {

            placementPose = hits[0].pose;

            var cameraForward = Camera.main.transform.forward;

            var cameraBearing = new Vector3(cameraForward.x, 0, cameraForward.z).normalized;

            placementPose.rotation = Quaternion.LookRotation(cameraBearing);            

        }

    }

}