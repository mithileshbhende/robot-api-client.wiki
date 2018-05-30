import com.jpm.robotics.client.RobotCommandImpl; 
import com.jpm.robotics.client.RobotStateRes;

public class ClientClass {

public static void main(String ag[]){
	
	RobotStateRes response = new RobotCommandImpl().getCurrentState();
	System.out.println(response.toString());
	
	RobotStateRes responseAfterInformReachedLocker = 
               new RobotCommandImpl().informReachedLocker();
	System.out.println(responseAfterInformReachedLocker.toString());
	

	RobotStateRes responseAfterInformLockerOpened =
                  new RobotCommandImpl().informLockerOpened();
	System.out.println(responseAfterInformLockerOpened.toString());
	

	RobotStateRes responseAfterInformReachedDesk = 
                     new RobotCommandImpl().informReachedDesk();
	System.out.println(responseAfterInformReachedDesk.toString());
	

	RobotStateRes responseAfterInformPackageDelivered = 
                          new RobotCommandImpl().informPackageDelivered();
	System.out.println(responseAfterInformPackageDelivered.toString());

	RobotStateRes responseAfterReachedBase = 
                          new RobotCommandImpl().informReachedBase();
	System.out.println(responseAfterReachedBase.toString());


	RobotStateRes responseAfterResetState = 
                                     new RobotCommandImpl().resetState();
	System.out.println(responseAfterResetState.toString());
	

}
}


# APIs 

* To Start:
http://robot-server-v1.herokuapp.com/commands?updateState=start&user=XXXX2 

* Reached Locker: 
http://robot-server-v1.herokuapp.com/commands?updateState=reachedLocker 

* Locker Opened:
http://robot-server-v1.herokuapp.com/commands?updateState=lockerOpened 

* Reached Desk:
http://robot-server-v1.herokuapp.com/commands?updateState=reachedDesk 

* Package Delivered To Desk:
http://robot-server-v1.herokuapp.com/commands?updateState=packageDelivered 

* Robot Reached Base :
http://robot-server-v1.herokuapp.com/commands?updateState=reachedBase

* Following resets the states of all the flags
http://robot-server-v1.herokuapp.com/reset 

* Following gets the current state of the flags.
http://robot-server-v1.herokuapp.com/commands

# Class RobotStateRes flags are as follows: 

* private String atBase; // Values Y/N; default Value Y
* private String proceedToLocker; // Values Y/N; default Value Y
* private String lockerOpened; // Values Y/N; default Value Y
* private String reachedLocker; // Values Y/N; default Value Y
* private String proceedToDesk; // Values Y/N; default Value Y
* private String reachedDesk; // Values Y/N; default Value Y
* private String packageDelivered; // Values Y/N; default Value Y
* private String user; // Values 0, 1, 2 ; default Value 0, Value calculated from the last digit of the SID. Works only for last digit 1 or 2 
