{
	"$schema": "MovieEvent-model"
	"type":"object",
	"properties":{
			"showId":{
				"type":"Integer"	
			},
			"movieId":{
				"type":"Integer"
			},
			"theaterName":{
				"type":"String"
			},
			"theaterAddress":{
				"type":"String"
			},
			"theaterCity":{
				"type":"String"
			},
			"theaterCapacity":{
				"type":"Integer"
			},
			"remainingSeats":{
				"type":"Integer"
			},
			"timings":{
				"type":"List<Date>"
			},
			"startDate":{
				"type":"Date"
			},
			"endDate":{
				"type":"Date"
			},
			"seatStruct":{
				"type":"File"
			}

}


{	"$schema": "TicketedEvent-model"
	"type":"object",
	"properties":{
			"id":{
				"type":"Integer"	
			},
			"name":{
				"type":"String"
			},
			"date":{
				"type":"Date"
			},
			"time":{
				"type":"Date"
			},
			"city":{
				"type":"String"
			},
			"location":{
				"type":"String"
			},
			"poster":{
				"type":"String"
			},
			"type":{
				"type":"String"
			},
			"capacity":{
				"type":"Integer"
			},
			"remainingSeats":{
				"type":"Integer"
			},
			"description":{
				"type":"String"
			},
			"price":{
				"type":"String"
			},
			"performers":{
				"type":"String"
			},
			"termsAndConditions":{
				"type":"String"
			},
			"notes":{
				"type":"String"
			}


}


{
	"$schema": "RSVPEvent-model"
	"type":"object",
	"properties":{
			"id":{
				"type":"Integer"	
			},
			"name":{
				"type":"String"
			},
			"startDate":{
				"type":"Date"
			},
			"startTime":{
				"type":"Date"
			},
			"endDate":{
				"type":"Date"
			},
			"endTime":{
				"type":"Date"
			},
			"city":{
				"type":"String"
			},
			"location":{
				"type":"String"
			},
			"poster":{
				"type":"String"
			},
			"type":{
				"type":"String"
			},
			"description":{
				"type":"String"
			},
			"performers":{
				"type":"String"
			},
			"termsAndConditions":{
				"type":"String"
			},
			"notes":{
				"type":"String"
			}


}




{
	"$schema": "User-model"
	"type":"object",
	"properties":{
			"username":{
				"type":"String"	
			},
			"password":{
				"type":"String"
			},
			"fullName":{
				"type":"String"
			},
			"contactNo":{
				"type":"String"
			},
			"email":{
				"type":"String"
			},
			"gender":{
				"type":"String"
			},
			"city":{
				"type":"String"
			}
}


{
	"$schema": "Movie-model"
	"type":"object",
	"properties":{
			"id":{
				"type":"Integer"
			},
			"name":{
				"type":"String"
			},
			"poster":{
				"type":"String"
			},
			"genre":{
				"type":"String"
			},
			"language":{
				"type":"String"
			},
			"reviews":{
				"type":"String"
			},
			"cast":{
				"type":"String"
			},
			"description":{
				"type":"String"
			},
			"rating":{
				"type":"Integer"
			}
}


