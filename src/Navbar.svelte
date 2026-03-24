<script>
    let time = new Date().toLocaleTimeString([], {
        hour: "2-digit",
        minute: "2-digit",
    });

    setInterval(() => {
        time = new Date().toLocaleTimeString([], {
            hour: "2-digit",
            minute: "2-digit",
        });
    }, 1000);
    let searchIcon = "/icons/search-icon.svg";
    let shoppingBag = "/icons/shopping-bag.svg";
</script>

<main>
    <div class="flex flex-row justify-between items-center px-6 py-10">
        <div class="w-fit h-auto flex flex-row justify-start items-center pl-4">
            <div class="Logo">
                <h2 class="text-xl font-medium font-neutral-medium">{time}</h2>
            </div>
        </div>
        <div
            class="w-fit h-auto flex flex-row justify-end items-center gap-8 pr-6"
        >
            <div
                class="flex flex-row justify-start items-center gap-2 border px-[0.9rem] py-2 rounded-[15px] border-solid border-black"
            >
                <img src={searchIcon} alt="Search Icon" class="w-6 h-6" />
                <input
                    type="text"
                    placeholder=""
                    class="text-base border-[none] outline-none font-neutral-mediu"
                />
            </div>
            <div class="shopping-icon">
                <img src={shoppingBag} alt="Shopping Bag" class="w-6 h-6" />
            </div>
        </div>
    </div>
</main>
