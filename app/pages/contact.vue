<script setup lang="ts">

</script>

<template>
  <div class="container mx-auto flex px-5 py-24 md:flex-row flex-col items-center">
    <div
        class="lg:flex-grow md:w-1/2 lg:pr-24 md:pr-16 flex flex-col md:items-start md:text-left mb-16 md:mb-0 items-center text-center">
      <img src="https://your.tj/wp-content/uploads/2020/06/unnamed-1.png">

      <p class="mb-8 leading-relaxed">ОАО «Памир Энерджи»

        Телефон:
        +992 (83522) 2-35-79
        2-25-10
        Адрес:
        Республика Таджикистан, Хорог, улица Гулмамадова, 75
        Категория:
        Другое, Производство, сырье
        Метки:
        ОАО "Памир Энерджи",Памирская энергетическая компания.</p>
      <div class="flex justify-center">
        <button class="inline-flex text-white bg-blue-900 border-0 py-2 px-6 focus:outline-none hover:bg-indigo-700 rounded text-lg">Call us</button>

      </div>
    </div>
    <div class="lg:max-w-lg lg:w-full md:w-1/2 w-5/6">
      <img class="object-cover object-center rounded" alt="hero" src="https://gdb.rferl.org/7a9351c8-b456-48c5-8e60-471003e358a3_w1200_r1.jpg">
    </div>
  </div>
  <div class="min-h-screen bg-white py-6 flex flex-col justify-center sm:py-12">
    <div class="relative py-3 sm:max-w-xl sm:mx-auto">
      <div
          class="absolute inset-0 bg-blue-700 shadow-lg transform -skew-y-6 sm:skew-y-0 sm:-rotate-6 sm:rounded-3xl">
      </div>
      <div class="text-white relative px-4 py-10 bg-blue-900 shadow-lg sm:rounded-3xl sm:p-20">

        <div class="text-center pb-6">
          <h1 class="text-3xl">Contact Us!</h1>

          <p class="text-gray-300">
            Fill up the form below to send us a message.
          </p>
        </div>

        <form>

          <input
              class="shadow mb-4 appearance-none border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline"
              type="text" placeholder="Name" name="name">

          <input
              class="shadow mb-4 appearance-none border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline"
              type="email" placeholder="Email" name="email">

          <input
              class="shadow mb-4 appearance-none border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline"
              type="text" placeholder="Subject" name="_subject">

          <textarea
              class="shadow mb-4 min-h-0 appearance-none border rounded h-64 w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline"
              type="text" placeholder="Type your message here..." name="message" style="height: 121px;"></textarea>

          <div class="flex justify-between">
            <input
                class="shadow bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-2 px-4 rounded focus:outline-none focus:shadow-outline"
                type="submit" value="Send ➤">
            <input
                class="shadow bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-2 px-4 rounded focus:outline-none focus:shadow-outline"
                type="reset">
          </div>

        </form>
      </div>
    </div>
  </div>
</template>

<style scoped>

</style>