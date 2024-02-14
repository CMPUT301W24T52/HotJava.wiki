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
| Store a list of saved events | Event |
| Query and display a list of notifications from the stored events | Event, Alert |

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
| Remove events, profiles, images  | Event, Image, User |
| Browse events, profiles, images  | Event, Image, User |

## Event
| Responsibilities | Collaborators |
| -------- | ------- |
| Maintain event details |  |
| Generate and validate QR codes | QRCode |
| Keep track of attendee check-ins | Attendee |
| Store associated announcements | Image |
| Store poster  | Image |
| Reference to organizer who created the event | Organizer |

## Image
| Responsibilities | Collaborators |
| -------- | ------- |
| January  | $250    |
| February | $80     |
| March    | $420    |

## QR Code
| Responsibilities | Collaborators |
| -------- | ------- |
| Generate unique QR code  | Event |
| Validate scanned QR code | Event, Attendee |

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

## Milestone
| Responsibilities | Collaborators |
| -------- | ------- |
| Check for milestone conditions  |  |

