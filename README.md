export default {
  async fetch(request, env) {
    const obj = await env.MY_BUCKET.get("some-key");
    if (obj === null) return new Response("Not found", { status: 404 });
    return new Response(obj.body);
  }
};
