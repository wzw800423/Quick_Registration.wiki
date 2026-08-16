2. Requirements & Installation

| Component | Version |
| --- | --- |
| Minecraft | 1.21.1 |
| NeoForge | ≥ 21.1.248 |
| Java | 21 (both build and runtime) |
| Gradle | 8.8 (via wrapper) |

### 2.1 Declare the dependency

Add GitHub Packages as a Maven repository in `build.gradle`. Note that GitHub Packages **always requires authentication**, even for public packages — a Personal Access Token (classic) with at least `read:packages` scope is needed:

    repositories {
        maven {
            url = uri('https://maven.pkg.github.com/wzw800423/Quick_Registration')
            credentials {
                username = project.findProperty('gpr.user') ?: System.getenv('GITHUB_ACTOR')
                password = project.findProperty('gpr.key')  ?: System.getenv('GITHUB_TOKEN')
            }
        }
        mavenCentral()
    }
    
    dependencies {
        // "implementation" — the library classes MUST be on the runtime classpath;
        // "compileOnly" will cause ClassNotFoundException in-game.
        implementation 'com.wzw:quick_registration:1.5.5'
    }

### 2.2 Declare the mod dependency

In `META-INF/neoforge.mods.toml`:

    [[dependencies."yourmodid"]]
    modId = "quick_registration"
    type = "required"
    versionRange = "[1.5.5,)"
    side = "BOTH"
    ordering = "NONE"

Never mark the dependency `optional` if your code references any `QuickRegistrationAPI` class directly — a missing optional dependency will still throw `ClassNotFoundException`.

### 2.3 Bootstrap the API

Create one static instance per mod and register it in your mod constructor.

    @Mod("mymod")
    public class MyMod {
        public static final String MOD_ID = "mymod";
        public static final QuickRegistrationAPI REG = QuickRegistrationAPI.create(MOD_ID);
    
        public MyMod(IEventBus modEventBus) {
            REG.register(modEventBus);      // registers Block, Item, Fluid, FluidType,
                                            // BlockEntityType, MenuType, RecipeType,
                                            // RecipeSerializer, CreativeModeTab DeferredRegisters
        }
    }