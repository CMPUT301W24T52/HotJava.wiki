## User
| **Responsibilities** | **Collaborators** |
| -------- | ------- |
| Return what type of user I am  |    |
| Maintain user profile information |     |
| Enable/Disable geolocation tracking of user  |   Location  |
| Upload/Delete profile picture | Image |

## Attendee
| **Responsibilities** | **Collaborators** |
| -------- | ------- |
| Inherits from User  | User |
| Scan QR Code to check in | QRCode  |
| Store a list of saved and checked-in events | Event |
| Query and display a list of notifications from the stored events | Event, Announcement |

## Organizer
| Responsibilities | Collaborators |
| -------- | ------- |
| Inherits from User  | User  |
| Create an event | Event |
| Delete an event | Event |
| Generate and share QR code | QRCode |
| Send notification to attendees of an event | Alert, Event, Attendees |
| Upload event poster | Event, Image |


## Admin
| Responsibilities | Collaborators |
| -------- | ------- |
| Inherits from User  | User |
| Remove events, profiles, images  | Event, Image, User |
| Browse events, profiles, images  | Event, Image, User |

## Event
| Responsibilities | Collaborators |
| -------- | ------- |
| Maintain event details |  |
| Store generated QR Codes | QRCode |
| Keep track of and view attendee check-ins | Attendee, Organizer |
| Store and display associated announcements | Image |
| Store and display poster  | Image |
| Reference to organizer who created the event | Organizer |
| Generate map with attendee locations | Map, Organizer, Attendee |

## CreateEventActivity
| Responsibilities | Collaborators |
| -------- | ------- |
| Display UI elements to populate event information |  |
| Enable selecting the start date and end date using dialogs |  |
| Enable the user to generate or choose a previously used QR Code | QR Code |
| Enable to user to add a poster to the Event |  |
| Handles the creation of the event and the posting to the database | Event, QR Code, User |

## QR Code
| Responsibilities | Collaborators |
| -------- | ------- |
| Generate unique QR code  | Event |
| Validate scanned QR code | Event, Attendee |
| Return a list of previously generated QR codes | Event, Organizer |

## Map
| Responsibilities | Collaborators |
| -------- | ------- |
| Generate instance at the location specified | Event, Attendee |

## Notification
| Responsibilities | Collaborators |
| -------- | ------- |
| Store message  | |
| Send message to user | User |
| Reference to event   | Event |

## Announcement
| Responsibilities | Collaborators |
| -------- | ------- |
| Inherits from Notification  | Notification |
| Send message to checked-in attendees | Event, Attendees |

## Milestone
| Responsibilities | Collaborators |
| -------- | ------- |
| Inherits from Notification  | Notification |
| Check for milestone conditions  |  |
| Send milestone to event organizer  | Event, Organizer |

