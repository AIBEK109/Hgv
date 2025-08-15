import pygame
from pygame.locals import *
from OpenGL.GL import *
from OpenGL.GLU import *
import numpy as np
import random
import math
import json
import os
from PIL import Image
import time

# ==================== КОНФИГУРАЦИЯ ====================
WINDOW_WIDTH = 1024
WINDOW_HEIGHT = 768
CHUNK_SIZE = 16
RENDER_DISTANCE = 8
WORLD_SEED = 42
GRAVITY = 0.05
JUMP_FORCE = 0.2
PLAYER_SPEED = 0.1
MOUSE_SENSITIVITY = 0.1

# ==================== ИНИЦИАЛИЗАЦИЯ ====================
pygame.init()
display = (WINDOW_WIDTH, WINDOW_HEIGHT)
pygame.display.set_mode(display, DOUBLEBUF | OPENGL)
pygame.display.set_caption("Minecraft-like Game")
pygame.mouse.set_visible(False)
pygame.event.set_grab(True)

# ==================== НАСТРОЙКА OPENGL ====================
gluPerspective(70, (display[0]/display[1]), 0.1, 200.0)
glEnable(GL_DEPTH_TEST)
glEnable(GL_CULL_FACE)
glCullFace(GL_BACK)
glEnable(GL_BLEND)
glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA)

# ==================== ГЛОБАЛЬНЫЕ ПЕРЕМЕННЫЕ ====================
world = {}
chunks = {}
player_pos = [0, 50, 0]
player_vel = [0, 0, 0]
player_rot = [0, 0]
player_on_ground = False
selected_block = 1
game_time = 0
is_paused = False
inventory_open = False
current_slot = 0

# ==================== БЛОКИ ====================
BLOCK_TYPES = {
    0: {"name": "Air", "solid": False, "texture": None},
    1: {"name": "Grass", "solid": True, "texture": (0, 0)},
    2: {"name": "Dirt", "solid": True, "texture": (1, 0)},
    3: {"name": "Stone", "solid": True, "texture": (2, 0)},
    4: {"name": "Wood", "solid": True, "texture": (3, 0)},
    5: {"name": "Leaves", "solid": True, "texture": (4, 0)},
    6: {"name": "Water", "solid": False, "texture": (5, 0)},
    7: {"name": "Sand", "solid": True, "texture": (6, 0)},
    8: {"name": "Coal Ore", "solid": True, "texture": (7, 0)},
    9: {"name": "Iron Ore", "solid": True, "texture": (0, 1)},
    10: {"name": "Gold Ore", "solid": True, "texture": (1, 1)},
}

# ==================== ИНВЕНТАРЬ ====================
inventory = {
    1: 64,  # Grass
    2: 64,  # Dirt
    3: 64,  # Stone
    4: 32,  # Wood
    5: 32,  # Leaves
    7: 16,  # Sand
    8: 8,   # Coal Ore
    9: 4,   # Iron Ore
    10: 2,  # Gold Ore
}

# ==================== ШУМ ПЕРЛИНА ====================
class PerlinNoise:
    def __init__(self, seed=42):
        self.seed = seed
        random.seed(seed)
        self.permutation = list(range(256))
        random.shuffle(self.permutation)
        self.permutation *= 2

    def fade(self, t):
        return t * t * t * (t * (t * 6 - 15) + 10)

    def lerp(self, a, b, t):
        return a + t * (b - a)

    def grad(self, hash, x, y, z):
        h = hash & 15
        u = x if h < 8 else y
        v = y if h < 4 else (x if h in (12, 14) else z)
        return (u if (h & 1) == 0 else -u) + (v if (h & 2) == 0 else -v)

    def noise(self, x, y, z):
        X = int(math.floor(x)) & 255
        Y = int(math.floor(y)) & 255
        Z = int(math.floor(z)) & 255
        x -= math.floor(x)
        y -= math.floor(y)
        z -= math.floor(z)
        u = self.fade(x)
        v = self.fade(y)
        w = self.fade(z)
        A = self.permutation[X] + Y
        AA = self.permutation[A] + Z
        AB = self.permutation[A + 1] + Z
        B = self.permutation[X + 1] + Y
        BA = self.permutation[B] + Z
        BB = self.permutation[B + 1] + Z
        return self.lerp(
            self.lerp(
                self.lerp(self.grad(self.permutation[AA], x, y, z),
                          self.grad(self.permutation[BA], x - 1, y, z), u),
                self.lerp(self.grad(self.permutation[AB], x, y - 1, z),
                          self.grad(self.permutation[BB], x - 1, y - 1, z), u), v),
            self.lerp(
                self.lerp(self.grad(self.permutation[AA + 1], x, y, z - 1),
                          self.grad(self.permutation[BA + 1], x - 1, y, z - 1), u),
                self.lerp(self.grad(self.permutation[AB + 1], x, y - 1, z - 1),
                          self.grad(self.permutation[BB + 1], x - 1, y - 1, z - 1), u), v), w)

# ==================== ЧАНК ====================
class Chunk:
    def __init__(self, x, z):
        self.x = x
        self.z = z
        self.blocks = {}
        self.mesh = None
        self.needs_update = True
        self.generated = False

    def get_block(self, x, y, z):
        return self.blocks.get((x, y, z), 0)

    def set_block(self, x, y, z, block_id):
        self.blocks[(x, y, z)] = block_id
        self.needs_update = True

    def generate_terrain(self, noise_gen):
        if self.generated:
            return
        for x in range(CHUNK_SIZE):
            for z in range(CHUNK_SIZE):
                world_x = self.x * CHUNK_SIZE + x
                world_z = self.z * CHUNK_SIZE + z
                
                # Генерация высоты
                height = int(noise_gen.noise(world_x * 0.02, 0, world_z * 0.02) * 20 + 30)
                
                # Создание слоёв
                for y in range(height):
                    if y == height - 1:
                        self.blocks[(x, y, z)] = 1  # Grass
                    elif y > height - 4:
                        self.blocks[(x, y, z)] = 2  # Dirt
                    else:
                        # Руды на глубине
                        if random.random() < 0.02:
                            self.blocks[(x, y, z)] = 8  # Coal
                        elif random.random() < 0.01:
                            self.blocks[(x, y, z)] = 9  # Iron
                        elif random.random() < 0.005:
                            self.blocks[(x, y, z)] = 10  # Gold
                        else:
                            self.blocks[(x, y, z)] = 3  # Stone
                
                # Вода на низинах
                if height < 25:
                    for y in range(height, 25):
                        self.blocks[(x, y, z)] = 6  # Water
                
                # Деревья
                if random.random() < 0.01 and height > 25:
                    self.generate_tree(x, height, z)
        
        self.generated = True
        self.needs_update = True

    def generate_tree(self, x, y, z):
        # Ствол дерева
        for i in range(5):
            self.blocks[(x, y + i, z)] = 4
        
        # Листва
        for dx in range(-2, 3):
            for dz in range(-2, 3):
                for dy in range(3):
                    if abs(dx) + abs(dz) + dy < 4:
                        leaf_x, leaf_y, leaf_z = x + dx, y + 3 + dy, z + dz
                        if (leaf_x, leaf_y, leaf_z) not in self.blocks:
                            self.blocks[(leaf_x, leaf_y, leaf_z)] = 5

    def build_mesh(self):
        if not self.needs_update:
            return
        
        vertices = []
        colors = []
        
        for (x, y, z), block_id in self.blocks.items():
            if block_id != 0:
                block_info = BLOCK_TYPES[block_id]
                self.add_block_to_mesh(vertices, colors, x, y, z, block_info)
        
        self.mesh = (vertices, colors)
        self.needs_update = False

    def add_block_to_mesh(self, vertices, colors, x, y, z, block_info):
        # Координаты вершин куба
        vx = [x - 0.5, x + 0.5]
        vy = [y - 0.5, y + 0.5]
        vz = [z - 0.5, z + 0.5]
        
        # Цвета граней
        base_color = self.get_block_color(block_info)
        face_colors = [
            [c * 0.8 for c in base_color],  # Левая
            [c * 0.8 for c in base_color],  # Правая
            [c * 1.0 for c in base_color],  # Передняя
            [c * 0.7 for c in base_color],  # Задняя
            [c * 1.2 for c in base_color],  # Верхняя
            [c * 0.6 for c in base_color],  # Нижняя
        ]
        
        # Грани куба
        faces = [
            # Левая грань (x-)
            [(vx[0], vy[1], vz[0]), (vx[0], vy[0], vz[0]), (vx[0], vy[0], vz[1]), (vx[0], vy[1], vz[1])],
            # Правая грань (x+)
            [(vx[1], vy[1], vz[1]), (vx[1], vy[0], vz[1]), (vx[1], vy[0], vz[0]), (vx[1], vy[1], vz[0])],
            # Передняя грань (z+)
            [(vx[0], vy[1], vz[1]), (vx[0], vy[0], vz[1]), (vx[1], vy[0], vz[1]), (vx[1], vy[1], vz[1])],
            # Задняя грань (z-)
            [(vx[1], vy[1], vz[0]), (vx[1], vy[0], vz[0]), (vx[0], vy[0], vz[0]), (vx[0], vy[1], vz[0])],
            # Верхняя грань (y+)
            [(vx[0], vy[1], vz[1]), (vx[1], vy[1], vz[1]), (vx[1], vy[1], vz[0]), (vx[0], vy[1], vz[0])],
            # Нижняя грань (y-)
            [(vx[0], vy[0], vz[0]), (vx[1], vy[0], vz[0]), (vx[1], vy[0], vz[1]), (vx[0], vy[0], vz[1])],
        ]
        
        for i, face in enumerate(faces):
            vertices.extend(face)
            colors.extend([face_colors[i]] * 4)

    def get_block_color(self, block_info):
        # Базовые цвета для каждого типа блока
        color_map = {
            1: (0.2, 0.8, 0.2),   # Grass
            2: (0.6, 0.4, 0.2),   # Dirt
            3: (0.5, 0.5, 0.5),   # Stone
            4: (0.6, 0.3, 0.1),   # Wood
            5: (0.1, 0.6, 0.1),   # Leaves
            6: (0.0, 0.3, 0.8),   # Water
            7: (0.9, 0.8, 0.5),   # Sand
            8: (0.2, 0.2, 0.2),   # Coal Ore
            9: (0.8, 0.8, 0.8),   # Iron Ore
            10: (1.0, 0.8, 0.0),  # Gold Ore
        }
        return color_map.get(block_info.get('id', 1), (1, 1, 1))

# ==================== МИР ====================
class World:
    def __init__(self):
        self.chunks = {}
        self.noise = PerlinNoise(WORLD_SEED)
        self.block_textures = {}

    def get_chunk_key(self, x, z):
        return (x // CHUNK_SIZE, z // CHUNK_SIZE)

    def get_chunk(self, x, z):
        chunk_key = self.get_chunk_key(x, z)
        if chunk_key not in self.chunks:
            chunk = Chunk(chunk_key[0], chunk_key[1])
            chunk.generate_terrain(self.noise)
            self.chunks[chunk_key] = chunk
        return self.chunks[chunk_key]

    def get_block(self, x, y, z):
        if y < 0 or y > 255:
            return 0
        chunk = self.get_chunk(x, z)
        local_x = x % CHUNK_SIZE
        local_z = z % CHUNK_SIZE
        return chunk.get_block(local_x, y, local_z)

    def set_block(self, x, y, z, block_id):
        chunk = self.get_chunk(x, z)
        local_x = x % CHUNK_SIZE
        local_z = z % CHUNK_SIZE
        chunk.set_block(local_x, y, local_z, block_id)

    def update_chunks(self, player_x, player_z):
        player_chunk_x = int(player_x) // CHUNK_SIZE
        player_chunk_z = int(player_z) // CHUNK_SIZE
        
        # Загрузка чанков вокруг игрока
        for dx in range(-RENDER_DISTANCE, RENDER_DISTANCE + 1):
            for dz in range(-RENDER_DISTANCE, RENDER_DISTANCE + 1):
                chunk_x = player_chunk_x + dx
                chunk_z = player_chunk_z + dz
                chunk_key = (chunk_x, chunk_z)
                if chunk_key not in self.chunks:
                    chunk = Chunk(chunk_x, chunk_z)
                    chunk.generate_terrain(self.noise)
                    self.chunks[chunk_key] = chunk

    def render(self):
        for chunk in self.chunks.values():
            if chunk.needs_update:
                chunk.build_mesh()
            
            if chunk.mesh:
                vertices, colors = chunk.mesh
                glBegin(GL_QUADS)
                for i, vertex in enumerate(vertices):
                    glColor3fv(colors[i])
                    glVertex3fv(vertex)
                glEnd()

# ==================== ИГРОК ====================
class Player:
    def __init__(self):
        self.position = [0, 50, 0]
        self.velocity = [0, 0, 0]
        self.rotation = [0, 0]
        self.on_ground = False
        self.health = 20
        self.hunger = 20

    def update(self, world):
        # Гравитация
        if not self.on_ground:
            self.velocity[1] -= GRAVITY
        
        # Перемещение
        self.position[0] += self.velocity[0]
        self.position[1] += self.velocity[1]
        self.position[2] += self.velocity[2]
        
        # Коллизия с блоками
        self.check_collision(world)
        
        # Замедление
        self.velocity[0] *= 0.9
        self.velocity[2] *= 0.9

    def check_collision(self, world):
        # Простая система коллизии
        player_radius = 0.3
        player_height = 1.8
        
        # Проверка на землю
        foot_y = int(self.position[1] - player_height/2)
        head_y = int(self.position[1] + player_height/2)
        
        # Проверка блоков вокруг игрока
        for x in range(int(self.position[0] - player_radius), int(self.position[0] + player_radius) + 1):
            for z in range(int(self.position[2] - player_radius), int(self.position[2] + player_radius) + 1):
                for y in range(foot_y, head_y + 1):
                    if world.get_block(x, y, z) != 0:
                        block_type = BLOCK_TYPES[world.get_block(x, y, z)]
                        if block_type["solid"]:
                            # Простое отталкивание
                            if self.velocity[1] < 0 and y > self.position[1]:  # Падение на блок
                                self.position[1] = y + 1 + player_height/2
                                self.velocity[1] = 0
                                self.on_ground = True
                            elif self.velocity[1] > 0 and y < self.position[1]:  # Удар головой
                                self.position[1] = y - player_height/2
                                self.velocity[1] = 0

    def move(self, forward, right):
        rad = math.radians(self.rotation[0])
        self.velocity[0] += (math.sin(rad) * forward + math.cos(rad) * right) * PLAYER_SPEED
        self.velocity[2] += (math.cos(rad) * forward - math.sin(rad) * right) * PLAYER_SPEED

    def jump(self):
        if self.on_ground:
            self.velocity[1] = JUMP_FORCE
            self.on_ground = False

# ==================== РЕНДЕРИНГ ====================
def setup_camera(player):
    glLoadIdentity()
    glRotatef(player.rotation[1], 1, 0, 0)
    glRotatef(player.rotation[0], 0, 1, 0)
    glTranslatef(-player.position[0], -player.position[1], -player.position[2])

def draw_crosshair():
    glPushMatrix()
    glLoadIdentity()
    glMatrixMode(GL_PROJECTION)
    glPushMatrix()
    glLoadIdentity()
    glOrtho(0, WINDOW_WIDTH, WINDOW_HEIGHT, 0, -1, 1)
    
    glDisable(GL_DEPTH_TEST)
    glColor3f(1, 1, 1)
    glLineWidth(2)
    
    glBegin(GL_LINES)
    glVertex2f(WINDOW_WIDTH/2 - 10, WINDOW_HEIGHT/2)
    glVertex2f(WINDOW_WIDTH/2 + 10, WINDOW_HEIGHT/2)
    glVertex2f(WINDOW_WIDTH/2, WINDOW_HEIGHT/2 - 10)
    glVertex2f(WINDOW_WIDTH/2, WINDOW_HEIGHT/2 + 10)
    glEnd()
    
    glEnable(GL_DEPTH_TEST)
    glPopMatrix()
    glMatrixMode(GL_MODELVIEW)
    glPopMatrix()

def draw_sky():
    glPushMatrix()
    glLoadIdentity()
    
    glBegin(GL_QUADS)
    # Верх (небо)
    glColor3f(0.4, 0.6, 1.0)
    glVertex3f(-100, 100, -100)
    glVertex3f(100, 100, -100)
    glVertex3f(100, 100, 100)
    glVertex3f(-100, 100, 100)
    
    # Низ (земля)
    glColor3f(0.2, 0.1, 0.05)
    glVertex3f(-100, -100, -100)
    glVertex3f(100, -100, -100)
    glVertex3f(100, -100, 100)
    glVertex3f(-100, -100, 100)
    glEnd()
    
    glPopMatrix()

def draw_hud(player):
    glPushMatrix()
    glLoadIdentity()
    glMatrixMode(GL_PROJECTION)
    glPushMatrix()
    glLoadIdentity()
    glOrtho(0, WINDOW_WIDTH, WINDOW_HEIGHT, 0, -1, 1)
    
    glDisable(GL_DEPTH_TEST)
    
    # Полоса здоровья
    glColor3f(1, 0, 0)
    glBegin(GL_QUADS)
    glVertex2f(20, 20)
    glVertex2f(20 + player.health * 10, 20)
    glVertex2f(20 + player.health * 10, 40)
    glVertex2f(20, 40)
    glEnd()
    
    # Полоса голода
    glColor3f(0, 1, 0)
    glBegin(GL_QUADS)
    glVertex2f(20, 50)
    glVertex2f(20 + player.hunger * 10, 50)
    glVertex2f(20 + player.hunger * 10, 70)
    glVertex2f(20, 70)
    glEnd()
    
    # Текст (упрощённый)
    glColor3f(1, 1, 1)
    # Здесь можно добавить отрисовку текста
    
    glEnable(GL_DEPTH_TEST)
    glPopMatrix()
    glMatrixMode(GL_MODELVIEW)
    glPopMatrix()

# ==================== МЕНЮ ====================
class Menu:
    def __init__(self):
        self.font = pygame.font.Font(None, 36)
        self.options = ["Resume", "Settings", "Quit"]
        self.selected = 0

    def draw(self):
        glPushMatrix()
        glLoadIdentity()
        glMatrixMode(GL_PROJECTION)
        glPushMatrix()
        glLoadIdentity()
        glOrtho(0, WINDOW_WIDTH, WINDOW_HEIGHT, 0, -1, 1)
        
        glDisable(GL_DEPTH_TEST)
        
        # Полупрозрачный фон
        glColor4f(0, 0, 0, 0.7)
        glBegin(GL_QUADS)
        glVertex2f(0, 0)
        glVertex2f(WINDOW_WIDTH, 0)
        glVertex2f(WINDOW_WIDTH, WINDOW_HEIGHT)
        glVertex2f(0, WINDOW_HEIGHT)
        glEnd()
        
        # Текст меню
        for i, option in enumerate(self.options):
            if i == self.selected:
                color = (1, 1, 0)
            else:
                color = (1, 1, 1)
            
            glColor3fv(color)
            # Здесь будет отрисовка текста
            
        glEnable(GL_DEPTH_TEST)
        glPopMatrix()
        glMatrixMode(GL_MODELVIEW)
        glPopMatrix()

# ==================== СИСТЕМА ВВОДА ====================
def handle_input(player, world):
    global selected_block, is_paused, inventory_open, current_slot
    
    keys = pygame.key.get_pressed()
    
    # Движение
    forward = 0
    right = 0
    
    if keys[K_w]:
        forward = 1
    if keys[K_s]:
        forward = -1
    if keys[K_a]:
        right = -1
    if keys[K_d]:
        right = 1
    
    player.move(forward, right)
    
    # Прыжок
    if keys[K_SPACE]:
        player.jump()
    
    # Инвентарь
    if keys[K_e]:
        inventory_open = not inventory_open
        time.sleep(0.2)  # Анти-спам
    
    # Смена блока
    if keys[K_1]:
        current_slot = 0
    if keys[K_2]:
        current_slot = 1
    if keys[K_3]:
        current_slot = 2
    if keys[K_4]:
        current_slot = 3
    
    # Пауза
    if keys[K_ESCAPE]:
        is_paused = not is_paused
        pygame.mouse.set_visible(is_paused)
        pygame.event.set_grab(not is_paused)
        time.sleep(0.2)

def handle_mouse(player, world):
    # Вращение камеры
    mouse_rel = pygame.mouse.get_rel()
    player.rotation[0] += mouse_rel[0] * MOUSE_SENSITIVITY
    player.rotation[1] -= mouse_rel[1] * MOUSE_SENSITIVITY
    player.rotation[1] = max(-90, min(90, player.rotation[1]))
    
    # Стрельба/взаимодействие
    if pygame.mouse.get_pressed()[0]:  # ЛКМ - удалить блок
        direction = get_look_direction(player)
        target = raycast(player.position, direction, world, max_distance=5)
        if target:
            world.set_block(*target, 0)  # Удалить блок
    
    if pygame.mouse.get_pressed()[2]:  # ПКМ - поставить блок
        direction = get_look_direction(player)
        target = raycast(player.position, direction, world, max_distance=5, place_mode=True)
        if target:
            # Получить тип блока из инвентаря
            block_types_list = list(inventory.keys())
            if current_slot < len(block_types_list):
                block_id = block_types_list[current_slot]
                if inventory[block_id] > 0:
                    world.set_block(*target, block_id)
                    inventory[block_id] -= 1

def get_look_direction(player):
    pitch = math.radians(player.rotation[1])
    yaw = math.radians(player.rotation[0])
    
    x = math.sin(yaw) * math.cos(pitch)
    y = math.sin(pitch)
    z = math.cos(yaw) * math.cos(pitch)
    
    length = math.sqrt(x*x + y*y + z*z)
    return (x/length, y/length, z/length)

def raycast(start_pos, direction, world, max_distance=10, place_mode=False):
    step = 0.1
    t = 0
    
    while t < max_distance:
        x = start_pos[0] + direction[0] * t
        y = start_pos[1] + direction[1] * t
        z = start_pos[2] + direction[2] * t
        
        block_x, block_y, block_z = int(round(x)), int(round(y)), int(round(z))
        
        if world.get_block(block_x, block_y, block_z) != 0:
            if place_mode:
                # Вернуть позицию для размещения блока
                prev_x = int(round(start_pos[0] + direction[0] * (t - step)))
                prev_y = int(round(start_pos[1] + direction[1] * (t - step)))
                prev_z = int(round(start_pos[2] + direction[2] * (t - step)))
                return (prev_x, prev_y, prev_z)
            else:
                return (block_x, block_y, block_z)
        
        t += step
    
    return None

# ==================== СИСТЕМА СОХРАНЕНИЯ ====================
class SaveSystem:
    @staticmethod
    def save_world(world, filename="world.json"):
        data = {}
        for chunk_key, chunk in world.chunks.items():
            chunk_data = {}
            for pos, block_id in chunk.blocks.items():
                chunk_data[f"{pos[0]},{pos[1]},{pos[2]}"] = block_id
            data[f"{chunk_key[0]},{chunk_key[1]}"] = chunk_data
        
        with open(filename, 'w') as f:
            json.dump(data, f)
    
    @staticmethod
    def load_world(world, filename="world.json"):
        if not os.path.exists(filename):
            return False
        
        with open(filename, 'r') as f:
            data = json.load(f)
        
        for chunk_key_str, chunk_data in data.items():
            chunk_coords = tuple(map(int, chunk_key_str.split(',')))
            chunk = Chunk(chunk_coords[0], chunk_coords[1])
            for pos_str, block_id in chunk_data.items():
                pos = tuple(map(int, pos_str.split(',')))
                chunk.blocks[pos] = block_id
            chunk.generated = True
            world.chunks[chunk_coords] = chunk
        
        return True

# ==================== ЭФФЕКТЫ ====================
class ParticleSystem:
    def __init__(self):
        self.particles = []
    
    def add_particle(self, x, y, z, vx, vy, vz, life=1.0):
        self.particles.append({
            'pos': [x, y, z],
            'vel': [vx, vy, vz],
            'life': life,
            'max_life': life
        })
    
    def update(self):
        for particle in self.particles[:]:
            particle['pos'][0] += particle['vel'][0]
            particle['pos'][1] += particle['vel'][1]
            particle['pos'][2] += particle['vel'][2]
            particle['vel'][1] -= 0.01  # Гравитация
            particle['life'] -= 0.02
            
            if particle['life'] <= 0:
                self.particles.remove(particle)
    
    def render(self):
        glBegin(GL_QUADS)
        for particle in self.particles:
            alpha = particle['life'] / particle['max_life']
            glColor4f(1, 1, 1, alpha)
            x, y, z = particle['pos']
            size = 0.1
            glVertex3f(x - size, y - size, z - size)
            glVertex3f(x + size, y - size, z - size)
            glVertex3f(x + size, y + size, z - size)
            glVertex3f(x - size, y + size, z - size)
        glEnd()

# ==================== ОСНОВНОЙ ЦИКЛ ИГРЫ ====================
def main():
    global game_time, is_paused, inventory_open
    
    # Создание объектов
    world = World()
    player = Player()
    menu = Menu()
    particles = ParticleSystem()
    save_system = SaveSystem()
    
    # Загрузка мира
    save_system.load_world(world)
    
    # Инициализация игрока
    player.position = [0, 50, 0]
    
    clock = pygame.time.Clock()
    
    print("Добро пожаловать в Minecraft-like игру!")
    print("Управление:")
    print("WASD - движение")
    print("Пробел - прыжок")
    print("Мышь - камера")
    print("ЛКМ - удалить блок")
    print("ПКМ - поставить блок")
    print("E - инвентарь")
    print("ESC - пауза")
    
    running = True
    while running:
        game_time += 1
        
        # Обработка событий
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False
            elif event.type == pygame.KEYDOWN:
                if event.key == pygame.K_F5:
                    # Сохранение мира
                    save_system.save_world(world)
                    print("Мир сохранён!")
        
        if not is_paused:
            # Обработка ввода
            handle_input(player, world)
            handle_mouse(player, world)
            
            # Обновление игрока
            player.update(world)
            
            # Обновление частиц
            particles.update()
            
            # Обновление чанков
            world.update_chunks(player.position[0], player.position[2])
        
        # Очистка экрана
        glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
        glClearColor(0.4, 0.6, 1.0, 1.0)  # Цвет неба
        
        if not is_paused:
            # Настройка камеры
            setup_camera(player)
            
            # Отрисовка неба
            draw_sky()
            
            # Отрисовка мира
            world.render()
            
            # Отрисовка частиц
            particles.render()
            
            # Отрисовка HUD
            draw_hud(player)
            draw_crosshair()
        else:
            # Отрисовка меню
            menu.draw()
        
        # Обновление экрана
        pygame.display.flip()
        clock.tick(60)
    
    # Сохранение перед выходом
    save_system.save_world(world)
    pygame.quit()

if __name__ == "__main__":
    main()
