
		targetError = abs(armSetpoint - pidSetpoint);
		
		if (distThisPeriod > targetError){
			pidSetpoint = armSetPoint;
		} else if (pidSetPoint < armSetPoint){
			pidSetpoint += distThisPeriod;
		} else{
			pidsetpoint -= distThisPeriod;
		}