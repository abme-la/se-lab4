# Testcases




| Id | Tested requirement | Initial state | Steps | Expected outcome |
|----| ------------------ | ------------- | ----- | ---------------- |
| 0  | For the first time the primary store is fired | Only primary store has a torpedo and has no random faliure | Fire a single torpedo | Expect success |
| 0  | For the first time the primary store is fired | Only primary store has a torpedo and has guaranteed faliure | Fire a single torpedo | Expect faliure |
| 1  | Stores are fired in an alternating fashion | Both stores have 1 torpedo | Fire a single torpedo twice | Expect succes both times |
| 1  | Stores are fired in an alternating fashion | Both stores have 1 torpedo first will fail | Fire a single torpedo twice | Expect faliure then success |
| 1  | Stores are fired in an alternating fashion | Both stores have 1 torpedo  will fail | Fire a second torpedo twice | Expect succes then faliure |
| 2  | But if the store next in line is empty, the ship tries to fire the other store. | Only secondary store has a torpedo no random faliure | Fire a single torpedo | Expect succes |
| 2  | But if the store next in line is empty, the ship tries to fire the other store. | Only secondary store has a torpedo guaranteed faliure | Fire a single torpedo | Expect faliure |
| 2  | But if the store next in line is empty, the ship tries to fire the other store. | Primary store has 1 secondary has 2 and there are no random faliures | Fire a single torpedo 4 times | Expect faliure only on 4th shot |
| 2  | But if the store next in line is empty, the ship tries to fire the other store. | Primary store has 4 secondary has 1 and there are no random faliures | Fire a single torpedo 5 times | Expect faliure only on 5th shot |
| 3  | Return whether at least one torpedo was fired successfully, and firing mode all tries to fire both of the torpedo stores  | Both stores have 1 torpedo and no random faliure | Fire all twice | Expect success then faliure |
| 3  | Return whether at least one torpedo was fired successfully, and firing mode all tries to fire both of the torpedo stores  | Both stores have 1 torpedo and first is guaranteed to fail | Fire all twice | Expect success then faliure |
| 3  | Return whether at least one torpedo was fired successfully, and firing mode all tries to fire both of the torpedo stores  | Both stores have 1 torpedo and second is guaranteed to fail | Fire all twice | Expect success then faliure |
| 3  | Return whether at least one torpedo was fired successfully, and firing mode all tries to fire both of the torpedo stores  | Both stores are empty | Fire all once | Expect failure |
| 3  | Return whether at least one torpedo was fired successfully, and firing mode all tries to fire both of the torpedo stores  | Both stores have 1 torpedo and guaranteed failure | Fire all once | Expect failure |
