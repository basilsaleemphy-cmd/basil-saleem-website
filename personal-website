
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Mail, BookOpen, Microscope, Globe } from "lucide-react";
import { motion } from "framer-motion";

export default function PersonalWebsite() {
  return (
    <div className="min-h-screen bg-gray-50 text-gray-900">
      {/* Hero Section */}
      <section className="px-6 py-20 max-w-6xl mx-auto">
        <motion.div
          initial={{ opacity: 0, y: 30 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.6 }}
          className="text-center"
        >
          <h1 className="text-4xl md:text-6xl font-bold tracking-tight">
            Basil Saleem K.T.
          </h1>
          <p className="mt-6 text-xl text-gray-600 max-w-2xl mx-auto">
            PhD Researcher in Cosmochemistry & Meteoritics | University of Chicago
          </p>
          <p className="mt-4 text-lg text-gray-500 max-w-3xl mx-auto">
            Investigating early Solar System materials, corundum grains, and cosmic dust to understand the origin and evolution of planetary systems.
          </p>
          <div className="mt-8 flex justify-center gap-4">
            <Button className="rounded-2xl px-6 py-5 text-lg">
              <Mail className="mr-2 h-5 w-5" /> Contact Me
            </Button>
            <Button variant="outline" className="rounded-2xl px-6 py-5 text-lg">
              <BookOpen className="mr-2 h-5 w-5" /> CV
            </Button>
          </div>
        </motion.div>
      </section>

      {/* About Section */}
      <section className="px-6 py-16 bg-white">
        <div className="max-w-5xl mx-auto">
          <h2 className="text-3xl font-semibold mb-6">About Me</h2>
          <p className="text-lg text-gray-700 leading-relaxed">
            I am a cosmochemistry researcher currently pursuing my PhD at the University of Chicago, with research work based at the Field Museum. My work focuses on primitive solar system materials, especially corundum and meteoritic components that preserve records of early nebular processes. 
            
            I am particularly interested in meteorite classification, early Solar System condensation, and extraterrestrial dust collection and analysis. My research integrates laboratory analysis, microscopy, and geochemical techniques to decode the formation history of planetary materials.
          </p>
        </div>
      </section>

      {/* Research Section */}
      <section className="px-6 py-16">
        <div className="max-w-6xl mx-auto">
          <h2 className="text-3xl font-semibold mb-10">Research Focus</h2>
          <div className="grid md:grid-cols-3 gap-8">
            <Card className="rounded-2xl shadow-md">
              <CardContent className="p-6">
                <Microscope className="h-8 w-8 mb-4" />
                <h3 className="text-xl font-semibold mb-2">Corundum Studies</h3>
                <p className="text-gray-600">
                  Investigating corundum grains as high-temperature condensates to understand early Solar System conditions and nebular processes.
                </p>
              </CardContent>
            </Card>

            <Card className="rounded-2xl shadow-md">
              <CardContent className="p-6">
                <Globe className="h-8 w-8 mb-4" />
                <h3 className="text-xl font-semibold mb-2">Meteorites & Classification</h3>
                <p className="text-gray-600">
                  Studying meteorites and their mineralogy to trace parent body processes and early planetary formation history.
                </p>
              </CardContent>
            </Card>

            <Card className="rounded-2xl shadow-md">
              <CardContent className="p-6">
                <BookOpen className="h-8 w-8 mb-4" />
                <h3 className="text-xl font-semibold mb-2">Cosmic Dust Research</h3>
                <p className="text-gray-600">
                  Collection and laboratory analysis of rooftop cosmic dust and micrometeorites to study extraterrestrial material influx.
                </p>
              </CardContent>
            </Card>
          </div>
        </div>
      </section>

      {/* Experience Section */}
      <section className="px-6 py-16 bg-white">
        <div className="max-w-5xl mx-auto">
          <h2 className="text-3xl font-semibold mb-8">Academic Experience</h2>
          <div className="space-y-6">
            <Card className="rounded-2xl shadow-sm">
              <CardContent className="p-6">
                <h3 className="text-xl font-semibold">PhD in Cosmochemistry</h3>
                <p className="text-gray-600">University of Chicago</p>
                <p className="mt-2 text-gray-700">
                  Research on early Solar System materials, meteoritics, and laboratory-based cosmochemical analysis.
                </p>
              </CardContent>
            </Card>

            <Card className="rounded-2xl shadow-sm">
              <CardContent className="p-6">
                <h3 className="text-xl font-semibold">Research Intern / Lab Researcher</h3>
                <p className="text-gray-600">Field Museum, Chicago</p>
                <p className="mt-2 text-gray-700">
                  Working on meteorite samples, mineral characterization, and cosmochemical investigations.
                </p>
              </CardContent>
            </Card>
          </div>
        </div>
      </section>

      {/* Contact Section */}
      <section className="px-6 py-20 text-center">
        <h2 className="text-3xl font-semibold mb-6">Get in Touch</h2>
        <p className="text-lg text-gray-600 mb-8">
          Open to collaborations in cosmochemistry, meteoritics, and planetary science research.
        </p>
        <Button className="rounded-2xl px-8 py-6 text-lg">
          <Mail className="mr-2 h-5 w-5" /> basil@example.com
        </Button>
      </section>

      {/* Footer */}
      <footer className="py-8 text-center text-gray-500 border-t">
        © {new Date().getFullYear()} Basil Saleem K.T. | Cosmochemistry Researcher
      </footer>
    </div>
  );
}
