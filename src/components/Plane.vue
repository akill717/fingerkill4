<template>
  <div ref="map" class="relative w-screen h-screen overflow-hidden bg-gray-200">
    <div ref="plane" class="absolute z-10 w-16 h-16 bg-blue-400"></div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from "vue";

let pWidth: number = 0; // 飞机宽度
let pHeight: number = 0; // 飞机高度
let timeOut: ReturnType<typeof setTimeout> | number = 0; // 武器持续时间重置
const map = ref<HTMLElement>(); // 地图
const plane = ref<HTMLElement>(); // 飞机
const x = ref<number>(0); // x 坐标
const y = ref<number>(0); // y 坐标
const screenWidth = window.innerWidth; // 屏幕宽度
const screenHeight = window.innerHeight; // 屏幕高度
const bulletInterval = ref<number>(); // 子弹生成
const isBigBullet = ref<boolean>(false); // 巨大子弹
let laserBulletElement: HTMLElement | null = null; // 激光子弹元素
const enemyInterval = ref<number>(); // 敌人生成
const bulletArray = ref<HTMLElement[]>([]); // 子弹数组
const weaponArray = ref<{ element: HTMLElement; type: string }[]>([]); // 武器数组
const enemyArray = ref<{ element: HTMLElement; HP: number }[]>([]); // 敌人数组

const handleMove = (e: MouseEvent) => {
  // 鼠标移动
  if (!plane.value) return;

  pWidth = plane.value.offsetWidth ?? 0;
  pHeight = plane.value.offsetHeight ?? 0;

  x.value = e.clientX - pWidth / 2;
  y.value = e.clientY - pHeight / 2;

  if (x.value <= 0) {
    // 左右边界
    x.value = 0;
  } else if (e.clientX + pWidth / 2 >= screenWidth) {
    x.value = screenWidth - pWidth;
  }

  if (y.value <= 0) {
    // 上下边界
    y.value = 0;
  } else if (e.clientY + pHeight / 2 >= screenHeight) {
    y.value = screenHeight - pHeight;
  }

  plane.value.style.left = `${x.value}px`;
  plane.value.style.top = `${y.value}px`;

  if (laserBulletElement) {
    laserBulletElement.style.left = x.value + pWidth / 2 + "px";
    laserBulletElement.style.bottom = screenHeight - y.value + "px";
    laserBulletElement.style.height = `${y.value}px`;
  }
};

const bullet = () => {
  // 子弹
  const bulletElement = document.createElement("div");
  let top = y.value;

  bulletElement.style.width = "10px";
  bulletElement.style.height = "10px";
  bulletElement.style.position = "absolute";
  bulletElement.style.left = x.value + pWidth / 2 + "px";
  bulletElement.style.top = y.value + pHeight / 2 + "px";
  bulletElement.style.backgroundColor = "yellow";
  map.value?.appendChild(bulletElement);
  bulletArray.value.push(bulletElement);

  const bulletMove = () => {
    top -= 20;
    bulletElement.style.top = top + "px";

    if (top <= 0) {
      bulletElement.remove();
      bulletArray.value = bulletArray.value.filter(
        (item) => item !== bulletElement,
      );
      return;
    }
    requestAnimationFrame(bulletMove);
  };

  requestAnimationFrame(bulletMove);
};

const overspeedBullet = () => {
  // 超速子弹
  const bulletElement = document.createElement("div");
  let top = y.value;

  bulletElement.style.width = "10px";
  bulletElement.style.height = "10px";
  bulletElement.style.position = "absolute";
  bulletElement.style.left = x.value + pWidth / 2 + "px";
  bulletElement.style.top = y.value + pHeight / 2 + "px";
  bulletElement.style.backgroundColor = "purple";
  map.value?.appendChild(bulletElement);
  bulletArray.value.push(bulletElement);

  const bulletMove = () => {
    top -= 50;
    bulletElement.style.top = top + "px";

    if (top <= 0) {
      bulletElement.remove();
      bulletArray.value = bulletArray.value.filter(
        (item) => item !== bulletElement,
      );
      return;
    }
    requestAnimationFrame(bulletMove);
  };

  requestAnimationFrame(bulletMove);
};

const bigBullet = () => {
  // 巨大子弹
  const bulletElement = document.createElement("div");
  let top = y.value;

  bulletElement.style.width = "50px";
  bulletElement.style.height = "50px";
  bulletElement.style.position = "absolute";
  bulletElement.style.left = `${x.value}px`;
  bulletElement.style.top = `${y.value}px`;
  bulletElement.style.backgroundColor = "pink";
  map.value?.appendChild(bulletElement);
  bulletArray.value.push(bulletElement);

  const bulletMove = () => {
    top -= 20;
    bulletElement.style.top = top + "px";

    if (top <= 0) {
      bulletElement.remove();
      bulletArray.value = bulletArray.value.filter(
        (item) => item !== bulletElement,
      );
      return;
    }
    requestAnimationFrame(bulletMove);
  };

  requestAnimationFrame(bulletMove);
};

const laserBullet = () => {
  // 激光子弹
  const laserElement = document.createElement("div");

  laserBulletElement = laserElement;
  laserElement.className = "laser";
  map.value?.appendChild(laserElement);
};

const bulletInit = () => {
  // 子弹初始化
  bulletInterval.value = window.setInterval(bullet, 150);
};

const enemy = () => {
  // 敌人
  const enemyElement = document.createElement("div");

  let size = Math.floor(Math.random() * (30 - 300) + 300);
  let top = -size;

  enemyElement.style.width = size + "px";
  enemyElement.style.height = size + "px";
  enemyElement.style.position = "absolute";
  enemyElement.style.left =
    Math.floor(Math.random() * (screenWidth - size - 0 + 1) + 0) + "px";
  enemyElement.style.top = top + "px";
  enemyElement.style.backgroundColor = "black";
  enemyElement.style.zIndex = "10";
  map.value?.appendChild(enemyElement);
  enemyArray.value.push({
    element: enemyElement,
    HP: size * 0.2,
  });

  const enemyMove = () => {
    top += (300 - size) * 0.015;

    if (enemyElement) {
      enemyElement.style.top = top + "px";

      if (top >= screenHeight + size) {
        enemyElement.remove();
        enemyArray.value = enemyArray.value.filter(
          (item) => item.element !== enemyElement,
        );
        return;
      }

      requestAnimationFrame(enemyMove);
    }
  };

  requestAnimationFrame(enemyMove);
};

const enemyInit = () => {
  // 敌人初始化
  enemyInterval.value = window.setInterval(enemy, 1500);
};

const createWeapon = (enemy: HTMLElement) => {
  // 武器增益生成
  const weaponElement = document.createElement("div");
  let top = 0;

  weaponElement.style.width = "25px";
  weaponElement.style.height = "25px";
  weaponElement.style.position = "absolute";
  weaponElement.style.border = "2px solid black";
  weaponElement.style.textAlign = "center";
  weaponElement.style.lineHeight = "25px";
  weaponElement.style.left = enemy.offsetLeft + enemy.offsetWidth / 2 + "px";
  weaponElement.style.top = enemy.offsetTop + enemy.offsetHeight / 2 + "px";
  map.value?.appendChild(weaponElement);
  top = weaponElement.offsetTop;

  const weaponMove = () => {
    top += 2;

    if (weaponElement) {
      weaponElement.style.top = top + "px";

      if (top >= screenHeight + weaponElement.offsetHeight) {
        weaponElement.remove();
        weaponArray.value = weaponArray.value.filter(
          (item) => item.element !== weaponElement,
        );
        return;
      }

      requestAnimationFrame(weaponMove);
    }
  };

  requestAnimationFrame(weaponMove);
  return weaponElement;
};

const collisionCheck = () => {
  // 子弹 敌人碰撞逻辑

  if (bulletArray.value.length > 0) {
    bulletArray.value.forEach((bullet, bulletIndex) => {
      // 有轨子弹
      enemyArray.value.forEach((enemy, enemyIndex) => {
        if (checkCollision(bullet, enemy.element)) {
          enemy.element.style.backgroundColor = "red";
          setTimeout(() => {
            enemy.element.style.backgroundColor = "black";
          });
          bullet.remove();
          bulletArray.value.splice(bulletIndex, 1);

          if (isBigBullet.value) {
            enemy.HP -= 15;
          } else {
            enemy.HP -= 1;
          }

          if (enemy.HP <= 0) {
            enemy.element.className = "enemyDead";

            setTimeout(() => {
              // 敌人死亡概率生成武器  30%
              if (Math.floor(Math.random() * 101) <= 30) {
                const weaponElement = createWeapon(enemy.element);
                const weaponType = ["S", "B", "L"];
                const type = weaponType[Math.floor(Math.random() * 3)];

                weaponElement.innerHTML = type;
                weaponArray.value.push({
                  element: weaponElement,
                  type,
                });
              }
              enemy.element.remove();
            }, 200);
            enemyArray.value.splice(enemyIndex, 1);
          }
        }
      });
    });
  }

  if (laserBulletElement) {
    enemyArray.value.forEach((enemy, enemyIndex) => {
      if (checkCollision(laserBulletElement as HTMLElement, enemy.element)) {
        // 激光
        if (!laserBulletElement) return;

        enemy.element.style.backgroundColor = "red";

        laserBulletElement.style.height =
          y.value -
          enemy.element.offsetTop -
          enemy.element.offsetHeight / 2 +
          "px";

        enemy.HP -= 0.7;

        if (enemy.HP <= 0) {
          enemy.element.className = "enemyDead";
          laserBulletElement.style.height = `${y.value}px`;

          setTimeout(() => {
            // 敌人死亡概率生成武器  30%
            if (Math.floor(Math.random() * 101) <= 30) {
              const weaponElement = createWeapon(enemy.element);
              const weaponType = ["S", "B", "L"];
              const type = weaponType[Math.floor(Math.random() * 3)];

              weaponElement.innerHTML = type;
              weaponArray.value.push({
                element: weaponElement,
                type,
              });
            }
            enemy.element.remove();
          }, 200);
          enemyArray.value.splice(enemyIndex, 1);
        }
      } else {
        enemy.element.style.backgroundColor = "black";
      }
    });
  }

  requestAnimationFrame(collisionCheck);
};

const weaponCollision = () => {
  // 武器  飞机碰撞逻辑
  weaponArray.value.forEach((item, index) => {
    if (plane.value) {
      if (checkCollision(plane.value, item.element)) {
        isBigBullet.value = false;
        laserBulletElement?.remove();
        laserBulletElement = null;
        item.element.remove();
        weaponArray.value.splice(index, 1);
        clearInterval(bulletInterval.value);

        if (item.type === "S") {
          clearTimeout(timeOut);
          bulletInterval.value = window.setInterval(overspeedBullet, 50);

          timeOut = setTimeout(() => {
            clearInterval(bulletInterval.value);
            bulletInit();
          }, 10000);
        }

        if (item.type === "B") {
          clearTimeout(timeOut);
          isBigBullet.value = true;
          bulletInterval.value = window.setInterval(bigBullet, 700);

          timeOut = setTimeout(() => {
            isBigBullet.value = false;
            clearInterval(bulletInterval.value);
            bulletInit();
          }, 10000);
        }

        if (item.type === "L") {
          clearTimeout(timeOut);
          laserBullet();

          timeOut = setTimeout(() => {
            laserBulletElement?.remove();
            bulletInit();
          }, 10000);
        }
      }
    }
  });

  requestAnimationFrame(weaponCollision);
};

const checkCollision = (element1: HTMLElement, element2: HTMLElement) => {
  // 碰撞算法
  if (
    element1.offsetLeft < element2.offsetLeft + element2.offsetWidth &&
    element1.offsetLeft + element1.offsetWidth > element2.offsetLeft &&
    element1.offsetTop < element2.offsetTop + element2.offsetHeight &&
    element1.offsetHeight + element1.offsetTop > element2.offsetTop
  )
    return true;
};

onMounted(() => {
  map.value?.addEventListener("mousemove", handleMove);
  bulletInit();
  enemyInit();
  collisionCheck();
  weaponCollision();
});

onUnmounted(() => {
  map.value?.removeEventListener("mousemove", handleMove);
  clearInterval(bulletInterval.value);
  clearInterval(enemyInterval.value);
  clearTimeout(timeOut);
});
</script>

<style>
.laser {
  width: 5px;
  height: 60px;
  box-shadow: 0px 0px 25px aqua;
  position: absolute;
  animation: linear 0.1s infinite line;
}

@keyframes line {
  from {
    transform: scaleX(1);
    background: linear-gradient(to top, white 20%, aqua);
  }
  to {
    transform: scaleX(2);
    background: linear-gradient(to top, white 10%, aqua);
  }
}

.enemyDead {
  animation: linear 0.2s enlarge;
}

@keyframes enlarge {
  from {
    transform: scale(1);
    opacity: 1;
  }
  to {
    transform: scale(1.2);
    opacity: 0;
  }
}
</style>
