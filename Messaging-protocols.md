#Protocols
##Registration
Request (from client):
`{`
    `type: 'request',`
    `target: 'registration',`
    `email: [email],`
    `login: [login],`
    `password: [password]`
`}`
Response (from server):
`{`
	`type: 'response',`
	`target: 'reqistration',`
	`status: [success]\[error],`
	`[error: [error massage]]`
`}`
##Autorisation
Request (from client):
`{`
    `type: 'request',`
    `target: 'autorisation',`
    `login: [login],`
    `password: [password]`
`}`
Response (from server):
`{`
	`type: 'response',`
	`target: 'autorisation',`
	`status: [success]\[error],`
	`[error: [error massage]]`
`}`
##Tracking
Request (from server):
`{`
	`type: 'request',`
	`target: 'location',`
`}`
Response (from client):
`{`
	`type: 'response',`
	`target: 'location',`
	`status: [success]\[error],`
	`[longitude: [double],`
	 `latitude: [double]]/`
	`[error: [error massage]]`
`}`
##Events
Encounter Start (from server)
`{`
	`type: 'event',`
	`target: 'encounter',`
	`message: 'start_encounter'`
`}`
Encounter End (from client-hunter)
`{`
	`type: 'event',`
	`target: 'encounter',`
	`message: '[hunter]\[runner] win'`
`}`
Encounter End (from client-client)
`{`
	`type: 'event',`
	`target: 'encounter',`
	`message: '[hunter]\[runner] win'`
`}`