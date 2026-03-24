<script>
    let clothes = [
        {
            image: "/assets/pinkcentertee.svg",
        },
        {
            image: "/assets/greencentertee.svg",
        },
        {
            image: "/assets/bluecentertee.svg",
        },
        {
            image: "/assets/yellowcentertee.svg",
        },
        {
            image: "/assets/pinksidetee.svg",
        },
        {
            image: "/assets/greensidetee.svg",
        },
        {
            image: "/assets/bluesidetee.svg",
        },
        {
            image: "/assets/yellowsidetee.svg",
        },
        {
            image: "/assets/pinkcenterhoodie.svg",
        },
        {
            image: "/assets/greencenterhoodie.svg",
        },
        {
            image: "/assets/bluecenterhoodie.svg",
        },
        {
            image: "/assets/yellowcenterhoodie.svg",
        },
        {
            image: "/assets/pinkcenterbeanie.svg",
        },
        {
            image: "/assets/greencenterbeanie.svg",
        },
        {
            image: "/assets/bluecenterbeanie.svg",
        },
        {
            image: "/assets/yellowcenterbeanie.svg",
        },
        {
            image: "/assets/pinkavatartee.svg",
        },
        {
            image: "/assets/greenavatartee.svg",
        },
        {
            image: "/assets/blueavatartee.svg",
        },
        {
            image: "/assets/yellowavatartee.svg",
        },
        {
            image: "/assets/pinksweatpants.svg",
        },
        {
            image: "/assets/greensweatpants.svg",
        },
        {
            image: "/assets/bluesweatpants.svg",
        },
        {
            image: "/assets/yellowsweatpants.svg",
        },
        {
            image: "/assets/pinkbeanielogo.svg",
        },
        {
            image: "/assets/greenbeanielogo.svg",
        },
        {
            image: "/assets/bluebeanielogo.svg",
        },
        {
            image: "/assets/yellowbeanielogo.svg",
        },
        {
            image: "/assets/pinkavatarhoodie.svg",
        },
        {
            image: "/assets/greenavatar.svg",
        },
        {
            image: "/assets/blueavatarhoodie.svg",
        },
        {
            image: "/assets/yellowavatarhoodie.svg",
        },
        {
            image: "/assets/pinkhockeytee.svg",
        },
        {
            image: "/assets/greenhockeytee.svg",
        },
        {
            image: "/assets/bluehockeytee.svg",
        },
        {
            image: "/assets/yellowhockeytee.svg",
        },
        {
            image: "/assets/pinktarptee.svg",
        },
        {
            image: "/assets/greentarptee.svg",
        },
        {
            image: "/assets/bluetarptee.svg",
        },
        {
            image: "/assets/yellowtarptee.svg",
        },
        {
            image: "/assets/pinkfootballhoodie.svg",
        },
        {
            image: "/assets/greenfootballhoodie.svg",
        },
        {
            image: "/assets/bluefootballhoodie.svg",
        },
        {
            image: "/assets/yellowfootballhoodie.svg",
        },
    ];
</script>

<main>
    <div
        class="flex flex-wrap flex-row gap-2 justify-center items-center gap-y-20 pb-10 px-2 py-5;"
    >
        {#each clothes as item}
            <img src={item.image} alt={item.title} />
        {/each}
    </div>
</main>
