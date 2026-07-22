Look at how ugly it is:

SET UP A MAP, MAPPING COORDINATES TO LISTS OF CRITTERS USING HASH FUNCTION HF
FOR EVERY CRITTER i:
	GET Map[CALL SnapPos WITH ARGUMENT Critters[i]] OR SET A NEW KEY WITH GIVEN VALUE IN MAP IF KEY NOT FOUND
	PUSH critters[i] TO MAP AT THE MAP KEY
FOR EVERY CRITTER i:
		NewCritterPos = CALL SnapPos WITH ARGUMENT(CALL critters[i].getPosition() WITH NO ARGUMENTS)
		It = CALL critterMap.find WITH ARGUMENT NewCritterPos
		IF It IS IN Map:
			distanceToTarget = FLOAT_MAX
			CritterIdx = -1;
			IF It DOES NOT EQUAL CALL critterMap.find WITH NO ARGUMENT:
				GET Map VALUE
				IF KEY.SIZE IS GREATER THAN 1:
					FOR EVERY CRITTER j:
						Dist = CALL calculateDistance WITH ARGUMENTS(CALL critters[i].getPosition WITH NO ARGUMENT, CALL critters[j].getPosition WITH NO ARGUMENT)
						IF Dist IS NOT EQUAL TO 0 AND Dist IS LESS THAN distanceToTarget:
							distanceToTarget = dist
							critterIdx = j
					IF critterIdx IS GREATER THAN -1:
						IF distanceToTarget IS LESS THAN CALL critters[i].getRadius WITH NO ARGUMENT + cellOccupants[critterIdx] AND NOT (CALL critters[i].isDirty WITH NO ARGUMENT OR critters.IsDead WITH NO ARGUMENT:
							N = CALL Normalise WITH ARGUMENT ( CALL SubtractVector WITH ARGUMENTS ( CALL cellOccupants -> GetPosition WITH NO ARGUMENT, CALL critters[i].GetPosition WITH NO ARGUMENT)) 
							CALL setVelocity WITH ARGUMENT (CALL scaleVector WITH ARGUMENTS (n, -MAX_VELOCITY)

							CALL critters[i].setDirty WITH NO ARGUMENT
