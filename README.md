# Jrs
Info for jujustu shenanigans-Jjk roblox
function dismissScare() {
  scare.style.display = 'none';
  audio.pause();
  audio.currentTime = 0;

  if (document.fullscreenElement) {
    document.exitFullscreen().catch(() => {});
  }
}

document.addEventListener('keydown', (event) => {
  if (event.key === 'Escape') dismissScare();
});
