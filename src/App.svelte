<script>
  import Navbar from "./Navbar.svelte";
  import Sidebar from "./Sidebar.svelte";
  import Content from "./Content.svelte";
  import Footer from "./Footer.svelte";
</script>

<main>
  <Navbar />
  <div class="flex flex-row">
    <Sidebar />
    <Content />
  </div>
  <Footer />
</main>
