Welcome to the Space-invaders-Assignment wiki!
## 1. Design
- **Entities:** Four `60x35` green `pygame.Rect` barriers stored in `barriers = [barrier_1, barrier_2, barrier_3, barrier_4]`.
- **Collision Logic:** Unified loop over `player_bullets + invader_bullets` checking `bullet.colliderect(barrier)`.
- **Diminishing Behaviour:** Each hit subtracts `2px` from both `width` and `height`, clamped at `0` with `max(0, ...)`.

## 2. Testing
| Test Case | Action | Expected Result | Status |
| :--- | :--- | :--- | :--- |
| **Player Shot** | Fire blue bullet upward into barrier | Barrier shrinks by 2px width & height; bullet removes | Pass |
| **Invader Shot** | Red bullet drops onto barrier | Barrier shrinks by 2px width & height; bullet removes | Pass |
| **Boundary (0px)** | Shoot barrier repeatedly until 0 | Dimensions stop at `0x0` with no crash | Pass |

## 3. Integration
- Uses standard `pygame.Rect` objects and list structures so it plugs directly into the main game loop alongside any player/invader modules.