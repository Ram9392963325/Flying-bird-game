import pygame
import random

pygame.init()

# Screen dimensions
WIDTH, HEIGHT = 800, 400
WIN = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Flying Bird Game")

# Colors
WHITE = (255, 255, 255)
SKY_BLUE = (135, 206, 235)
BLACK = (0, 0, 0)
GREY = (100, 100, 100)
GREEN = (50, 210, 50)
BROWN = (139, 69, 19)
RED = (200, 0, 0)
DARK_RED = (150, 0, 0)
BLUE = (30, 144, 255)
DARK_BLUE = (0, 0, 200)
ORANGE = (255, 69, 0)

# Frame rate
FPS = 60

# Dragon parameters
DRAGON_WIDTH, DRAGON_HEIGHT = 60, 40
DRAGON_SPEED_DOWN = 7

# Font
FONT = pygame.font.SysFont('comicsans', 30)
BIG_FONT = pygame.font.SysFont('comicsans', 60)


def draw_button(win, text, x, y, w, h, color, text_color=BLACK):
    """Draws a button and returns its Rect"""
    pygame.draw.rect(win, color, (x, y, w, h), border_radius=8)
    text_surf = FONT.render(text, True, text_color)
    win.blit(text_surf, (x + w//2 - text_surf.get_width()//2, y + h//2 - text_surf.get_height()//2))
    return pygame.Rect(x, y, w, h)


class Dragon:
    def __init__(self, x, color, dark_color, controls, name="Player"):
        self.x = x
        self.y = HEIGHT - 150
        self.width = DRAGON_WIDTH
        self.height = DRAGON_HEIGHT
        self.vel_y = 0
        self.gravity = 0.8
        self.jump_power = -15
        self.is_jumping = False
        self.color = color
        self.dark_color = dark_color
        self.controls = controls
        self.rect = pygame.Rect(self.x, self.y, self.width, self.height)
        self.name = name

    def jump(self):
        if not self.is_jumping:
            self.vel_y = self.jump_power
            self.is_jumping = True

    def move_down(self):
        self.y += DRAGON_SPEED_DOWN
        if self.y > HEIGHT - 100:
            self.y = HEIGHT - 100
        self.rect.topleft = (self.x, self.y)

    def update(self):
        self.vel_y += self.gravity
        self.y += self.vel_y
        if self.y >= HEIGHT - 100:
            self.y = HEIGHT - 100
            self.is_jumping = False
            self.vel_y = 0
        if self.y <= 0:
            self.y = 0
            self.vel_y = 0
        self.rect.topleft = (self.x, self.y)

    def draw(self, win):
        pygame.draw.rect(win, self.color, self.rect)
        pygame.draw.polygon(win, self.dark_color, [
            (self.rect.left - 10, self.rect.top + 10),
            (self.rect.left + 10, self.rect.bottom - 10),
            (self.rect.left + 20, self.rect.bottom - 10)
        ])


class Cloud:
    def __init__(self):
        self.x = random.randint(WIDTH, WIDTH + 100)
        self.y = random.randint(50, 150)
        self.speed = random.uniform(0.5, 1.5)

    def update(self):
        self.x -= self.speed
        if self.x < -80:
            self.x = random.randint(WIDTH, WIDTH + 100)
            self.y = random.randint(50, 150)
            self.speed = random.uniform(0.5, 1.5)

    def draw(self, win):
        pygame.draw.ellipse(win, WHITE, (self.x, self.y, 50, 30))
        pygame.draw.ellipse(win, WHITE, (self.x + 20, self.y - 10, 50, 40))
        pygame.draw.ellipse(win, WHITE, (self.x + 40, self.y, 50, 30))


class Obstacle:
    def __init__(self):
        self.type = random.choice(["rock", "tree", "fireball"])
        if self.type == "fireball":
            self.width = 30
            self.height = 30
            self.y = HEIGHT - 70
        else:
            self.width = random.choice([20, 40, 60])
            self.height = random.choice([40, 60, 30])
            self.y = HEIGHT - 100 + (60 - self.height)
        self.x = WIDTH + random.randint(0, 300)
        self.speed = 8
        self.rect = pygame.Rect(self.x, self.y, self.width, self.height)

    def update(self):
        self.x -= self.speed
        self.rect.topleft = (self.x, self.y)

    def draw(self, win):
        if self.type == "rock":
            pygame.draw.rect(win, GREY, self.rect)
        elif self.type == "tree":
            trunk = pygame.Rect(self.x + self.width//2 - 5, self.y + self.height//2, 10, self.height//2)
            leaves = pygame.Rect(self.x, self.y, self.width, self.height//2)
            pygame.draw.rect(win, BROWN, trunk)
            pygame.draw.ellipse(win, (34, 139, 34), leaves)
        elif self.type == "fireball":
            pygame.draw.circle(win, ORANGE, (self.x + self.width//2, self.y + self.height//2), self.width//2)


def draw_window(dragon1, dragon2, clouds, obstacles, scores, multiplayer):
    WIN.fill(SKY_BLUE)
    for cloud in clouds:
        cloud.draw(WIN)
    pygame.draw.rect(WIN, GREEN, (0, HEIGHT - 40, WIDTH, 40))
    for obstacle in obstacles:
        obstacle.draw(WIN)

    dragon1.draw(WIN)
    if multiplayer:
        dragon2.draw(WIN)

    WIN.blit(FONT.render(f"{dragon1.name} Score: {scores[0]}", True, RED), (20, 10))
    if multiplayer:
        WIN.blit(FONT.render(f"{dragon2.name} Score: {scores[1]}", True, BLUE), (WIDTH - 220, 10))
    pygame.display.update()


def game_over_screen(scores, winner, multiplayer):
    while True:
        WIN.fill(SKY_BLUE)
        over_text = BIG_FONT.render("Game Over!", True, BLACK)
        if multiplayer:
            winner_text = FONT.render(f"{winner} Wins!", True, RED if winner == "Player 1" else BLUE)
        else:
            winner_text = FONT.render(f"Final Score: {scores[0]}", True, BLACK)

        WIN.blit(over_text, (WIDTH//2 - over_text.get_width()//2, HEIGHT//3 - 50))
        WIN.blit(winner_text, (WIDTH//2 - winner_text.get_width()//2, HEIGHT//3 + 20))
        restart_btn = draw_button(WIN, "Restart", WIDTH//2 - 110, HEIGHT//2 + 100, 100, 50, GREEN)
        quit_btn = draw_button(WIN, "Quit", WIDTH//2 + 10, HEIGHT//2 + 100, 100, 50, RED)
        pygame.display.update()

        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.MOUSEBUTTONDOWN:
                if restart_btn.collidepoint(event.pos):
                    main_menu()
                if quit_btn.collidepoint(event.pos):
                    pygame.quit()
                    exit()


def input_names():
    """Screen to input player names for multiplayer"""
    name1 = ""
    name2 = ""
    active_input = 1  # 1 for player1, 2 for player2
    input_rect1 = pygame.Rect(WIDTH//2 - 100, HEIGHT//3, 200, 40)
    input_rect2 = pygame.Rect(WIDTH//2 - 100, HEIGHT//3 + 60, 200, 40)
    color_inactive = GREY
    color_active = GREEN
    color1 = color_active
    color2 = color_inactive
    running = True
    while running:
        WIN.fill(SKY_BLUE)
        title = BIG_FONT.render("Enter Player Names", True, BLACK)
        WIN.blit(title, (WIDTH//2 - title.get_width()//2, HEIGHT//4 - 50))

        # Draw input boxes
        pygame.draw.rect(WIN, color1, input_rect1, 2)
        pygame.draw.rect(WIN, color2, input_rect2, 2)
        text1 = FONT.render(name1, True, BLACK)
        text2 = FONT.render(name2, True, BLACK)
        WIN.blit(text1, (input_rect1.x + 5, input_rect1.y + 5))
        WIN.blit(text2, (input_rect2.x + 5, input_rect2.y + 5))

        info_text = FONT.render("Press ENTER to start", True, BLACK)
        WIN.blit(info_text, (WIDTH//2 - info_text.get_width()//2, HEIGHT//2 + 50))

        pygame.display.update()

        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.MOUSEBUTTONDOWN:
                if input_rect1.collidepoint(event.pos):
                    active_input = 1
                    color1 = color_active
                    color2 = color_inactive
                elif input_rect2.collidepoint(event.pos):
                    active_input = 2
                    color1 = color_inactive
                    color2 = color_active
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_RETURN and name1 and name2:
                    running = False
                elif event.key == pygame.K_BACKSPACE:
                    if active_input == 1:
                        name1 = name1[:-1]
                    else:
                        name2 = name2[:-1]
                else:
                    if active_input == 1 and len(name1) < 10:
                        name1 += event.unicode
                    elif active_input == 2 and len(name2) < 10:
                        name2 += event.unicode
    return name1, name2


def start_game(multiplayer=False, names=None):
    clock = pygame.time.Clock()
    if multiplayer and names:
        dragon1 = Dragon(50, RED, DARK_RED, controls={"jump": pygame.K_w, "down": pygame.K_s}, name=names[0])
        dragon2 = Dragon(150, BLUE, DARK_BLUE, controls={"jump": pygame.K_UP, "down": pygame.K_DOWN}, name=names[1])
    else:
        dragon1 = Dragon(50, RED, DARK_RED, controls={"jump": pygame.K_w, "down": pygame.K_s})
        dragon2 = Dragon(150, BLUE, DARK_BLUE, controls={"jump": pygame.K_UP, "down": pygame.K_DOWN})

    clouds = [Cloud() for _ in range(5)]
    obstacles = [Obstacle()]
    scores = [0, 0]
    run = True

    while run:
        clock.tick(FPS)
        keys = pygame.key.get_pressed()

        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key == dragon1.controls["jump"]:
                    dragon1.jump()
                if multiplayer and event.key == dragon2.controls["jump"]:
                    dragon2.jump()

        if keys[dragon1.controls["down"]]:
            dragon1.move_down()
        if multiplayer and keys[dragon2.controls["down"]]:
            dragon2.move_down()

        # Update
        dragon1.update()
        if multiplayer:
            dragon2.update()
        for cloud in clouds:
            cloud.update()
        for obstacle in obstacles[:]:
            obstacle.update()
            if obstacle.x + obstacle.width < 0:
                obstacles.remove(obstacle)
                obstacles.append(Obstacle())
                scores[0] += 1
                if multiplayer:
                    scores[1] += 1

        # Collisions
        for obstacle in obstacles:
            if dragon1.rect.colliderect(obstacle.rect):
                if multiplayer:
                    game_over_screen(scores, dragon2.name, multiplayer=True)
                else:
                    game_over_screen(scores, dragon1.name, multiplayer=False)
            if multiplayer and dragon2.rect.colliderect(obstacle.rect):
                game_over_screen(scores, dragon1.name, multiplayer=True)

        draw_window(dragon1, dragon2, clouds, obstacles, scores, multiplayer)


def main_menu():
    """Start screen to select mode"""
    while True:
        WIN.fill(SKY_BLUE)
        title = BIG_FONT.render("Flying Bird Game", True, BLACK)
        WIN.blit(title, (WIDTH//2 - title.get_width()//2, HEIGHT//3 - 60))

        # Dynamic button sizing
        padding_x = 30
        padding_y = 15

        single_text = FONT.render("Single Player", True, BLACK)
        multi_text = FONT.render("Multiplayer", True, BLACK)
        quit_text = FONT.render("Quit", True, BLACK)

        single_w = single_text.get_width() + padding_x
        single_h = single_text.get_height() + padding_y
        multi_w = multi_text.get_width() + padding_x
        multi_h = multi_text.get_height() + padding_y
        quit_w = quit_text.get_width() + padding_x
        quit_h = quit_text.get_height() + padding_y

        single_btn = draw_button(WIN, "Single Player",
                                 WIDTH//2 - single_w - 10, HEIGHT//2,
                                 single_w, single_h, GREEN)
        multi_btn = draw_button(WIN, "Multiplayer",
                                WIDTH//2 + 10, HEIGHT//2,
                                multi_w, multi_h, BLUE)
        quit_btn = draw_button(WIN, "Quit",
                               WIDTH//2 - quit_w//2, HEIGHT//2 + 100,
                               quit_w, quit_h, RED)

        pygame.display.update()

        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.MOUSEBUTTONDOWN:
                if single_btn.collidepoint(event.pos):
                    start_game(multiplayer=False)
                if multi_btn.collidepoint(event.pos):
                    names = input_names()  # Ask for names
                    start_game(multiplayer=True, names=names)
                if quit_btn.collidepoint(event.pos):
                    pygame.quit()
                    exit()


if __name__ == "__main__":
    main_menu()
