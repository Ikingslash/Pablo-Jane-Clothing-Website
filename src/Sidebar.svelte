<script>
    let logo = "/icons/logo.svg";
</script>

<main>
    <div
        class=" h-screen min-w-[215px] max-w-[20%] flex flex-col justify-start items-center px-4 py-14 sticky top-0 z-10"
    >
        <div class="w-[190px] h-[190px] overflow-hidden rounded-[100%]">
            <img
                src={logo}
                alt="Logo"
                class="w-full h-full object-cover block"
            />
        </div>
        <div class="flex flex-col items-start">
            <div class="text-2xl font-bold text-[#FF77BC]">
                <h3>pablojane</h3>
            </div>
            <a
                href="/all"
                class="text-[1.4em] font-medium text-[#D9D9D9] hover:text-[#FF77BC]"
                >all</a
            >
            <a
                href="/tops"
                class="text-[1.4em] font-medium text-[#D9D9D9] hover:text-[#FF77BC]"
                >tops</a
            >
            <a
                href="/hoodies"
                class="text-[1.4em] font-medium text-[#D9D9D9] hover:text-[#FF77BC]"
                >hoodies</a
            >
            <a
                href="/sweatpants"
                class="text-[1.4em] font-medium text-[#D9D9D9] hover:text-[#FF77BC]"
                >sweatpants</a
            >
            <a
                href="/beanies"
                class="text-[1.4em] font-medium text-[#D9D9D9] hover:text-[#FF77BC]"
                >beanies</a
            >
        </div>
    </div>
</main>
