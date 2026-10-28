# Startup Scripts

```js
const $Campfire = Java.loadClass('net.minecraft.world.level.block.CampfireBlock')
const $Chest = Java.loadClass('net.minecraft.world.level.block.entity.ChestBlockEntity')
const $ItemEntity = Java.loadClass('net.minecraft.world.entity.item.ItemEntity')
const $Particles = Java.loadClass('net.minecraft.core.particles.ParticleTypes')


/**
 * @param {Internal.Entity} entity
 * @returns {Internal.LivingEntity|null}
 */
function npcOwner(entity) {
    let data = entity.getEasyNPCOwnerData()
    return data == null ? null : data.getOwner()
}

/**
 * @param {Internal.ServerLevel} world
 * @param {BlockPos} pos
 * @returns {Internal.ChestBlockEntity|null}
 */
function npcChest(world, pos) {
    let be = world.getBlockEntity(pos)
    return be instanceof $Chest ? be : null
}

/**
 * @param {Internal.ChestBlockEntity} chest
 * @returns {number}
 */
function npcChestSlot(chest) {
    for (let i = 0; i < chest.getContainerSize(); i++) {
        if (!chest.getItem(i).isEmpty()) return i
    }
    return -1
}

/**
 * @param {Internal.Entity} entity
 * @param {BlockPos} pos
 * @param {string} kind
 * @returns {boolean}
 */
function npcValid(entity, pos, kind) {
    let world = entity.level

    if (kind == 'chest') {
        let chest = npcChest(world, pos)
        if (chest == null || npcChestSlot(chest) < 0) return false

        let owner = npcOwner(entity)

        return owner != null
            && owner.isAlive()
            && owner.level == world
            && entity.distanceToSqr(owner) <= 64
    }

    let block = world.getBlock(pos)

    if (!(block.getBlockState().getBlock() instanceof $Campfire)) return false

    if (kind == 'light') {
        return $Campfire.canLight(block.getBlockState())
    }

    return block.getProperties().get("lit") == "true"
}

/**
 * @param {Internal.Entity} entity
 * @param {BlockPos} pos
 * @param {string} kind
 * @returns {void}
 */
function npcWork(entity, pos, kind) {
    let world = entity.level
    let currentTime = world.getTime()
    let next_work_time = entity.getPersistentData().getLong("next_work_time")

    if (currentTime < next_work_time) return;

    entity.getPersistentData().putLong("next_work_time", currentTime + 10)

    if (kind == 'chest') {
        let owner = npcOwner(entity)
        let chest = npcChest(world, pos)

        if (owner == null || chest == null) return

        let slot = npcChestSlot(chest)
        if (slot < 0) return

        let stack = chest.removeItem(
            slot,
            Math.min(8, chest.getItem(slot).getCount())
        )

        if (stack.isEmpty()) return

        let item = new $ItemEntity(
            world,
            entity.x,
            entity.y + 1,
            entity.z,
            stack
        )

        let dx = owner.x - entity.x
        let dz = owner.z - entity.z
        let distance = Math.max(1, Math.sqrt(dx * dx + dz * dz))

        item.setDeltaMovement(
            new Vec3d(
                    dx / distance * 0.35,
                    0.25,
                    dz / distance * 0.35
            )
        )

        item.setDefaultPickUpDelay()

        // Return the items to their original slot if spawning fails.
        if (!world.addFreshEntity(item)) {
            let remaining = chest.getItem(slot)

            if (remaining.isEmpty()) {
                chest.setItem(slot, stack)
            } else {
                remaining.grow(stack.getCount())
            }
        }

        chest.setChanged()
        return
    }

    let light = kind == 'light'
    let campfire = world.getBlock(pos)

    campfire.set(campfire.getId(), {"lit": light})

    if (!light) {
        $Campfire.dowse(entity, world, pos, campfire.getBlockState())
    }

    world.sendParticles(
        light ? $Particles.FLAME : $Particles.SMOKE,
        pos.getX() + 0.5,
        pos.getY() + 0.6,
        pos.getZ() + 0.5,
        12,
        0.2,
        0.15,
        0.2,
        0.02
    )
}

/**
 * @param {Internal.NPCHandle} npc
 * @param {Internal.ObjectiveDataEntry} entry
 * @param {string} kind
 * @returns {Internal.Goal}
 */
function npcBuildWorkGoal(npc, entry, kind) {
    let target = null
    let nextSearch = 0
    let age = 0
    let done = false
    let skipped = {}

    return ScriptGoalBuilder.create()
        .flags(['MOVE', 'LOOK'])
        .canUse(() => {
            let entity = npc.getEntity()
            if (entity == null) return false

            let now = Number(entity.level.gameTime)
            if (now < nextSearch) return false

            nextSearch = now + 40
            target = null

            for (let key in skipped) {
                if (skipped[key] <= now) delete skipped[key]
            }

            let best = Infinity
            let cx = Math.floor(entity.x)
            let cy = Math.floor(entity.y)
            let cz = Math.floor(entity.z)

            for (let x = -6; x <= 6; x++) {
                for (let y = -2; y <= 2; y++) {
                    for (let z = -6; z <= 6; z++) {
                        let distance = x*x + y*y + z*z
                        if (distance >= best) continue

                        let pos = new BlockPos(cx+x, cy+y, cz+z)
                        let key = pos.getX() + ','
                            + pos.getY() + ','
                            + pos.getZ()

                        if (
                            skipped[key] != null
                            && skipped[key] > now
                        ) {
                            continue
                        }

                        if (npcValid(entity, pos, kind)) {
                            target = pos
                            best = distance
                        }
                    }
                }
            }

            return target != null
        })
        .canContinueToUse(() => {
            let entity = npc.getEntity()

            return entity != null
                && !done
                && age < 200
                && target != null
                && npcValid(entity, target, kind)
        })
        .start(() => {
            age = 0
            done = false
        })
        .requiresUpdateEveryTick(() => true)
        .tick(() => {
            let entity = npc.getEntity()
            if (entity == null || target == null) return

            age++

            let x = target.getX() + 0.5
            let y = target.getY() + 0.5
            let z = target.getZ() + 0.5

            entity.getLookControl().setLookAt(x, y, z)

            let dx = entity.x - x
            let dy = entity.y - y
            let dz = entity.z - z

            if (dx*dx + dy*dy + dz*dz <= 6.25) {
                npcWork(entity, target, kind)
                done = true
            } else if (age == 1 || age % 20 == 0) {
                let accepted = entity.getNavigation().moveTo(
                    x,
                    target.getY(),
                    z,
                    entry.getSpeedModifier()
                )

                if (!accepted) done = true
            }
        })
        .stop(() => {
            let entity = npc.getEntity()

            if (entity != null) {
                entity.getNavigation().stop()

                let now = Number(entity.level.gameTime)

                if (
                    target != null
                    && npcValid(entity, target, kind)
                ) {
                    let delay = kind == 'chest' && done && age < 200
                        ? 40
                        : 200

                    let key = target.getX() + ','
                        + target.getY() + ','
                        + target.getZ()

                    skipped[key] = now + delay
                }

                nextSearch = now + 40
            }

            target = null
        })
        .build()
}

EasyNPCStartupEvents.registerObjective(event => {
    let kinds = ['extinguish', 'light', 'chest']

    kinds.forEach(kind => {
        event.registerConfigured(
            'kjsen_demo:' + kind,
            ScriptObjectiveBuilder.create()
                .defaultPriority(2)
                .hasTravelObjective(true)
                .goal((npc, entry) =>
                    npcBuildWorkGoal(npc, entry, kind)
                )
        )
    })
})
```

# Server Scripts

```js
const NPC_PRESET =
    'kubejs_easynpc:easy_npc/preset/guide.npc.snbt'

const $EntityTypes = Java.loadClass('net.minecraft.world.entity.EntityType')
const NPC_Items = Java.loadClass('net.minecraft.world.item.Items')
const $ParticleTypes = Java.loadClass('net.minecraft.core.particles.ParticleTypes')


/**
 * @param {Internal.ServerPlayer} player
 * @param {string} id
 * @returns {Internal.NPCHandle}
 */
function npcHandle(player, id) {
    return EasyNPC.get(
        player.server,
        UUID.fromString(String(id))
    )
}

/**
 * @param {Internal.NPCHandle} npc
 * @param {Internal.ServerPlayer} player
 * @param {string} text
 * @returns {void}
 */
function npcSay(npc, player, text) {
    npc.getActions().getMessage().sendTo(player, text)
}

/**
 * @param {string} key
 * @returns {Internal.ActionDataSet}
 */
function npcActions(key) {
    return EasyNPC.actionSet([
        EasyNPC.scriptAction('npc.' + key)
    ])
}

/**
 * @param {Internal.NPCHandle} npc
 * @param {string} label
 * @param {string} text
 * @param {string[][]} buttons
 * @returns {void}
 */
function npcPage(npc, label, text, buttons) {
    let d = npc.getDialog()

    d.setDialog(
        d.createDialog(
            label,
            String(npc.getEntity().getName().getString()),
            text
        )
    )

    d.setButtons(
        label,
        buttons.map(b =>
            d.createButton(b[0], b[1], npcActions(b[0]))
        )
    )
}

/**
 * @param {Internal.NPCHandle} npc
 * @returns {void}
 */
function npcInteract(npc) {
    npc.getActions().getAction().setEventActions(
        'on_interaction',
        EasyNPC.actionSet([
            EasyNPC.scriptAction('npc.home')
        ])
    )
}

/**
 * @param {Internal.ServerPlayer} player
 * @returns {string[]}
 */
function npcBList(player) {
    let text = player.persistentData.getString('kjsenGuidesB')
    let ids = text == '' ? [] : text.split(',')

    // Saved NPCs still count toward the limit while unloaded.
    return ids.filter(id => npcHandle(player, id).exists())
}

/**
 * @param {Internal.ServerPlayer} player
 * @param {string[]} ids
 * @returns {void}
 */
function npcSaveB(player, ids) {
    player.persistentData.putString(
        'kjsenGuidesB',
        ids.join(',')
    )
}

/**
 * @param {Internal.NPCHandle} npc
 * @returns {void}
 */
function npcStop(npc) {
    npc.getPause().resume()

    npc.getEntity().getEasyNPCPendingActionHandler()
        .cancelPendingActions()

    let o = npc.getObjectives()

    o.getAll().forEach(entry => {
        o.remove(String(entry.getId()))
    })

    npc.getEntity().getNavigation().stop()
}

/**
 * @param {Internal.NPCHandle} npc
 * @param {number} index
 * @returns {void}
 */
function npcConfigureB(npc, index) {
    npc.getEntity().setCustomName(
        Text.of('Guide B #' + index)
    )

    npc.getAttributes().getCombat()
        .setBoolean('is_invulnerable', true)

    npc.getAttributes().getMovement()
        .setBoolean('is_immovable', false)

    npc.getAttributes().getMovement()
        .setNavigationType('ground')

    npc.getTrading().setType('none')
    npc.getDialog().clearDialogs()
    npc.getDialog().setType('standard')

    npcStop(npc)

    npcPage(
        npc,
        'default',
        'Select an objective. Switching removes the previous one.',
        [
            ['builtin', 'Built-in Objectives'],
            ['custom', 'Custom Objectives'],
            ['stop', 'Stop all objectives'],
            ['pause', 'Pause / resume']
        ]
    )

    npcPage(
        npc,
        'builtin',
        'Use built-in EasyNPC objectives.',
        [
            ['follow', 'Follow owner'],
            ['stroll', 'Random stroll'],
            ['look', 'Look at nearby players'],
            ['home', 'Back']
        ]
    )

    npcPage(
        npc,
        'custom',
        'Find targets within six blocks horizontally and two blocks vertically, then approach and interact.',
        [
            ['extinguish', 'Extinguish nearby campfires'],
            ['light', 'Light nearby campfires'],
            ['chest', 'Throw chest items to owner'],
            ['home', 'Back']
        ]
    )

    npc.getActions().getState()
        .setText('kjsen_demo:mode', 'idle')

    npcInteract(npc)
}

/**
 * @param {Internal.NPCHandle} npc
 * @returns {void}
 */
function npcConfigureA(npc) {
    npc.getEntity().setCustomName(Text.of('Guide A'))

    npc.getAttributes().getCombat()
        .setBoolean('is_invulnerable', true)

    npc.getAttributes().getMovement()
        .setBoolean('is_immovable', true)

    npc.getDialog().clearDialogs()
    npc.getDialog().setType('standard')

    npcPage(
        npc,
        'default',
        'Dialogs, a random-event shop, and Guide B summoning.',
        [
            ['state', 'Dialogs and states'],
            ['shop', 'Open shop'],
            ['summon_b', 'Summon Guide B (up to three)']
        ]
    )

    npcPage(
        npc,
        'state',
        'Your personal flag and this Guide A\'s successful event count.',
        [
            ['stats', 'View counters and flag'],
            ['flag', 'Toggle my flag'],
            ['secret', 'Flag-gated dialog'],
            ['bubble', 'Speech bubble'],
            ['restock', 'Restock shop'],
            ['home', 'Back']
        ]
    )

    npcPage(
        npc,
        'secret',
        'This page is gated by EasyNPC\'s native PLAYER_TAG condition.',
        [['state', 'Back']]
    )

    npc.getDialog().setConditions('secret', [
        EasyNPC.condition('player_tag')
            .withName('kjsen_demo_unlocked')
    ])

    let star = Item.of('minecraft:nether_star', 1, {
        kjsenEventStar: true,
        kjsenSource: String(npc.uuid),
        display: {
            Name: JSON.stringify({
                text: 'Chaos Star',
                color: 'light_purple',
                italic: false
            }),
            Lore: [
                JSON.stringify({
                    text: 'Automatically consumed after the trade.',
                    color: 'gray',
                    italic: false
                }),
                JSON.stringify({
                    text: 'Triggers a random event: creatures, lightning, particles, and more.',
                    color: 'gold',
                    italic: false
                })
            ]
        }
    })

    let trading = npc.getTrading()

    trading.setType('advanced')

    trading.setOffers([
        trading.createSimpleOffer(
            Item.of('minecraft:emerald'),
            star,
            64
        )
    ])

    trading.clearTradeActions()
    trading.setOfferActions(0, npcActions('random_event'))

    npcInteract(npc)

    npc.getActions().getState()
        .setNumber('kjsen_demo:ab_version', 1)
}


// Spawn Guide A on first login; upgrade an existing guide only once.
PlayerEvents.loggedIn(event => {
    let player = event.player

    if (player.persistentData.contains('kjsenGuide')) {
        let npc = npcHandle(
            player,
            player.persistentData.getString('kjsenGuide')
        )

        if (
            npc.isLoaded()
            && npc.getActions().getState()
                .get('kjsen_demo:ab_version') == null
        ) {
            npcConfigureA(npc)
        }

        return
    }

    let npc = EasyNPC.spawn(
        player.serverLevel(),
        NPC_PRESET,
        player.x + 2,
        player.y,
        player.z,
        EasyNPC.spawnOptions()
            .type('data')
            .owner(player)
            .identifier('example:guide')
    )

    npcConfigureA(npc)

    player.persistentData.putString(
        'kjsenGuide',
        String(npc.uuid)
    )
})


/**
 * @param {Internal.ServerPlayer} player
 * @param {string} source
 * @returns {boolean}
 */
function npcTakeStar(player, source) {
    /**
     * @param {Internal.ItemStack} stack
     * @returns {boolean}
     */
    function matches(stack) {
        if (
            stack.isEmpty()
            || stack.getItem() != Items.NETHER_STAR
        ) {
            return false
        }

        let tag = stack.getNbt()

        return tag != null
            && tag.getBoolean('kjsenEventStar')
            && tag.getString('kjsenSource') == source
    }

    // A normal trade may place the result on the cursor.
    let menu = player.containerMenu
    let carried = menu.getCarried()

    if (matches(carried)) {
        carried.shrink(1)
        menu.setCarried(carried)
        menu.broadcastChanges()
        return true
    }

    // A shift-click trade usually places the result in the inventory.
    let inventory = player.getInventory()

    for (let i = 0; i < inventory.getContainerSize(); i++) {
        if (matches(inventory.getItem(i))) {
            inventory.removeItem(i, 1)
            inventory.setChanged()
            menu.broadcastChanges()
            return true
        }
    }

    return false
}

/**
 * @param {Internal.ServerPlayer} player
 * @returns {string}
 */
function npcRandomEvent(player) {
    player.closeMenu()

    let world = player.level
    let choice = Math.floor(Math.random() * 6)

    if (choice < 4) {
        let types = [
            $EntityTypes.PIG,
            $EntityTypes.SHEEP,
            $EntityTypes.CHICKEN,
            $EntityTypes.LIGHTNING_BOLT
        ]

        let names = [
            'Spawn a pig',
            'Spawn a sheep',
            'Spawn a chicken',
            'Lightning strike'
        ]

        let entity = types[choice].create(world)

        if (entity == null) {
            throw new Error('Could not create the event entity.')
        }

        entity.setPos(
            player.x + 4,
            player.y,
            player.z
        )

        if (!world.addFreshEntity(entity)) {
            throw new Error('The event entity spawn was rejected.')
        }

        return names[choice]
    }

    world.sendParticles(
        choice == 4 ? $ParticleTypes.HEART : $ParticleTypes.PORTAL,
        player.x,
        player.y + 1,
        player.z,
        60,
        0.8,
        0.8,
        0.8,
        0.05
    )

    return choice == 4 ? 'Heart particles' : 'Portal particles'
}


EasyNPCEvents.scriptAction(event => {
    let player = event.player
    if (player == null) return

    let npc = event.npc
    let id = String(npc.uuid)

    let isA = id == player.persistentData.getString('kjsenGuide')
    let isB = !isA && npcBList(player).indexOf(id) >= 0

    if (!isA && !isB) return

    let key = String(event.details.get('key'))

    if (key.indexOf('npc.') != 0) return
    key = key.substring(4)

    if (key == 'home') {
        if (isA) {
            player.persistentData.putInt(
                'kjsenVisits',
                player.persistentData.getInt('kjsenVisits') + 1
            )
        }

        npc.getDialog().getDialogAction()
            .open(player, 'default')

        return
    }

    if (isA) {
        switch (key) {
            case 'state':
                npc.getDialog().getDialogAction()
                    .open(player, 'state')
                break

            case 'shop':
                npc.getTrading().open(player)
                break

            case 'restock':
                npc.getTrading().resetUses()
                npcSay(npc, player, 'Shop restocked.')
                break

            case 'bubble':
                npc.getActions().getMessage()
                    .showBubbleFor('Welcome to the demo!', 80)
                break

            case 'flag': {
                let flag = !player.persistentData
                    .getBoolean('kjsenFlag')

                player.persistentData.putBoolean(
                    'kjsenFlag',
                    flag
                )

                if (flag) {
                    player.addTag('kjsen_demo_unlocked')
                } else {
                    player.removeTag('kjsen_demo_unlocked')
                }

                npcSay(npc, player, 'Flag=' + flag)
                break
            }

            case 'secret':
                if (
                    !npc.getDialog().getDialogAction()
                        .openIfConditionsMet(player, 'secret')
                ) {
                    npcSay(npc, player, 'Enable your flag first.')
                }
                break

            case 'stats': {
                let total = npc.getActions().getState()
                    .get('kjsen_demo:events')

                npcSay(
                    npc,
                    player,
                    'Menu opens: '
                        + player.persistentData.getInt('kjsenVisits')
                        + '; flag='
                        + player.persistentData.getBoolean('kjsenFlag')
                        + '; events='
                        + (total == null ? 0 : total.asNumber())
                        + '; Guide B='
                        + npcBList(player).length
                        + '/3'
                )
                break
            }

            case 'summon_b': {
                let ids = npcBList(player)
                npcSaveB(player, ids)

                if (ids.length >= 3) {
                    npcSay(
                        npc,
                        player,
                        'The limit is three. Unloaded Guide B NPCs also count.'
                    )
                    break
                }

                let b = EasyNPC.spawn(
                    player.serverLevel(),
                    NPC_PRESET,
                    player.x + 3,
                    player.y,
                    player.z,
                    EasyNPC.spawnOptions()
                        .type('data')
                        .owner(player)
                        .identifier('example:guide_b')
                )

                npcConfigureB(b, ids.length + 1)

                ids.push(String(b.uuid))
                npcSaveB(player, ids)

                npcSay(
                    npc,
                    player,
                    'Summoned Guide B. Current count: ' + ids.length + '/3.'
                )
                break
            }

            case 'random_event': {
                let server = player.server
                let uuid = player.uuid
                let source = id

                // Wait for the trade result to reach the cursor or inventory, then consume one.
                server.scheduleInTicks(1, task => {
                    let p = server.getPlayerList().getPlayer(uuid)
                    if (p == null) return

                    if (!npcTakeStar(p, source)) {
                        p.tell(
                            'The special Nether Star was not found; no event was triggered.'
                        )
                        return
                    }

                    let result = npcRandomEvent(p)
                    p.tell('Chaos Star: ' + result)

                    if (npc.isLoaded()) {
                        let state = npc.getActions().getState()
                        let old = state.get('kjsen_demo:events')

                        state.setBy(
                            'kjsen_demo:events',
                            state.createNumber(
                                (old == null ? 0 : old.asNumber()) + 1
                            ),
                            p
                        )
                    }
                })

                break
            }
        }

        return
    }

    // Guide B dialog actions follow.
    if (key == 'builtin' || key == 'custom') {
        npc.getDialog().getDialogAction().open(player, key)
        return
    }

    if (key == 'pause') {
        if (npc.getPause().isPaused()) {
            npc.getPause().resume()
        } else {
            npc.getPause().pause()
        }

        npcSay(
            npc,
            player,
            'Paused=' + npc.getPause().isPaused()
        )
        return
    }

    let builtin = {
        follow: 'follow_owner',
        stroll: 'random_stroll',
        look: 'look_at_player'
    }

    let custom = ['extinguish', 'light', 'chest']

    if (
        key != 'stop'
        && builtin[key] == null
        && custom.indexOf(key) < 0
    ) {
        return
    }

    npcStop(npc)

    let objectives = npc.getObjectives()

    if (builtin[key] != null) {
        objectives.addEntry(
            objectives.createEntry(builtin[key])
                .setSpeedModifier(1)
        )
    } else if (custom.indexOf(key) >= 0) {
        objectives.addEntry(
            objectives.createCustomEntry('kjsen_demo:' + key)
                .setSpeedModifier(1)
        )
    }

    npc.getActions().getState()
        .setText('kjsen_demo:mode', key)

    npcSay(npc, player, 'Current mode: ' + key)
})


// Sneak-right-click with an empty hand to open the menu as a fallback.
ItemEvents.entityInteracted(event => {
    let player = event.player

    if (
        !player.isShiftKeyDown()
        || !event.item.isEmpty()
    ) {
        return
    }

    let id = String(event.target.uuid)

    if (
        id != player.persistentData.getString('kjsenGuide')
        && npcBList(player).indexOf(id) < 0
    ) {
        return
    }

    let npc = npcHandle(player, id)
    if (!npc.isLoaded()) return

    npc.getDialog().getDialogAction()
        .open(player, 'default')

    event.cancel()
})

```