#MASIRealChute.cs

*This documentation is automatically generated from source code.*

###realchute.CutParachute()


 Cut all deployed parachutes (RealChute as well as stock).
 

###realchute.DeployParachute()


 Deploys any parachutes (RealChute as well as stock).
 

###realchute.DeploymentSafe()


 Returns 1 if it is safe to deploy all parachutes, 0 if it is safe for
 some parachutes, or -1 if it is dangerous for all parachutes.  Returns
 1 if there are no parachutes.
 

###realchute.GetParachuteArmed()


 Returns 1 if at least one RealChute parachute is armed, 0
 otherwise.
 

###realchute.GetParachuteArmedOrDeployed()


 Returns 1 is at least one RealChute parachute is armed or deployed,
 or if any stock parachutes are deployed; 0 otherwise.
 

###realchute.GetParachuteDeployed()


 Returns 1 if at least one RealChute or stock parachute is deployed;
 0 otherwise.
 

###realchute.ToggleParachuteArmed()


 Toggles the armed state of any RealChute parachutes.
 

