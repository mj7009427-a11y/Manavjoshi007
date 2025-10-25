import React, { useState, useEffect } from "react";
import { motion } from "framer-motion";

const API_KEY = "YOUR_YOUTUBE_API_KEY";
const CHANNEL_ID = "UC-REPLACE_WITH_CHANNEL_ID";

function App() {
  const [videos, setVideos] = useState([]);
  const [liveVideo, setLiveVideo] = useState(null);
  const [subscriberCount, setSubscriberCount] = useState(null);

  useEffect(() => {
    // Fetch latest videos
    fetch(
      `https://www.googleapis.com/youtube/v3/search?key=${API_KEY}&channelId=${CHANNEL_ID}&part=snippet,id&order=date&maxResults=5`
    )
      .then((res) => res.json())
      .then((data) => {
        const videoLinks = data.items.map(
          (item) => `https://www.youtube.com/embed/${item.id.videoId}`
        );
        setVideos(videoLinks);
      });

    // Fetch channel stats
    fetch(
      `https://www.googleapis.com/youtube/v3/channels?part=statistics&id=${CHANNEL_ID}&key=${API_KEY}`
    )
      .then((res) => res.json())
      .then((data) => {
        setSubscriberCount(data.items[0].statistics.subscriberCount);
      });

    // Check live stream
    fetch(
      `https://www.googleapis.com/youtube/v3/search?part=snippet&channelId=${CHANNEL_ID}&type=video&eventType=live&key=${API_KEY}`
    )
      .then((res) => res.json())
      .then((data) => {
        if (data.items.length > 0) {
          setLiveVideo(`https://www.youtube.com/embed/${data.items[0].id.videoId}`);
        }
      });
  }, []);

  return (
    <div className="min-h-screen bg-gray-100 dark:bg-gray-900">
      <header className="bg-red-600 text-white p-6 text-center text-3xl font-extrabold shadow-md">
        Manav Joshi YouTube Channel
      </header>

      <main className="p-6">
        <section className="text-center mb-10">
          <h1 className="text-4xl font-extrabold mb-3 text-gray-900 dark:text-white">
            Latest Videos
          </h1>
          <p className="text-gray-700 dark:text-gray-300 mb-4">
            Subscriber Count: {subscriberCount ? subscriberCount : "Loading..."}
          </p>
        </section>

        <section className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
          {videos.map((video, index) => (
            <motion.div
              key={index}
              className="bg-white dark:bg-gray-800 rounded-2xl shadow-lg overflow-hidden hover:scale-105 transition-transform duration-300"
              whileHover={{ scale: 1.05 }}
            >
              <iframe
                width="100%"
                height="220"
                src={video}
                title={`YouTube Video ${index + 1}`}
                frameBorder="0"
                allowFullScreen
              ></iframe>
            </motion.div>
          ))}
        </section>

        {liveVideo && (
          <section className="mt-12 text-center">
            <h2 className="text-3xl font-bold mb-4 text-gray-900 dark:text-white">
              Live Stream
            </h2>
            <iframe
              width="100%"
              height="360"
              src={liveVideo}
              title="Live Stream"
              frameBorder="0"
              allowFullScreen
              className="rounded-lg"
            ></iframe>
          </section>
        )}
      </main>

      <footer className="bg-gray-800 dark:bg-gray-900 text-white p-6 text-center mt-10 shadow-inner">
        © 2025 Manav Joshi. All Rights Reserved.
      </footer>
    </div>
  );
}

export default App;
